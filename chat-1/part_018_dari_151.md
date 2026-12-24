<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 18 dari 151
FILE-INI          : part_018_dari_151.md
KATA-GLOBAL       : #68,280 s.d. #72,281 dari 650,101 kata (4,002 kata)
SHA256-ISI        : edde7807f723
ID-MASUK          : [BATAS-017]  <-- cocokkan dengan ID-KELUAR di akhir part_017_dari_151.md
TERSAMBUNG-DARI   : part_017_dari_151.md (berakhir di kata global #68,279)
AKHIR-BAGIAN-LALU : "... Pterodactyl Panel, Wings, Nextcloud, dan status-monitor langsung menyesuaikan IP Wi-Fi kost, sekaligus periksa log dispatcher-nya:"
AWAL-BAGIAN-INI   : "Bash sudo /usr/local/bin/homelab-sync-ip.sh ls -la /etc/NetworkManager/dispatcher.d/ /etc/networkd-dispatcher/routable.d/ 2>/dev/null journalctl -u NetworkManager-dispatcher --since "1 hour ago" ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Bash
sudo /usr/local/bin/homelab-sync-ip.sh
ls -la /etc/NetworkManager/dispatcher.d/ /etc/networkd-dispatcher/routable.d/ 2>/dev/null
journalctl -u NetworkManager-dispatcher --since "1 hour ago" --no-pager
Verifikasi: Skrip selesai dijalankan tanpa galat dan menampilkan alamat IP Wi-Fi kost yang baru terpasang pada layanan homelab.

Perbaiki Hook Otomatis Agar Menunggu IPv4 & Gateway Siap Saat Pindah Wi-Fi
Aktifkan NetworkManager-dispatcher dan pasang hook yang merespons event up, dhcp4-change, serta connectivity-change pada wlp3s0 dengan jeda tunggu hingga gateway default benar-benar aktif sebelum menjalankan /usr/local/bin/homelab-sync-ip.sh:

Bash
sudo systemctl enable --now NetworkManager-dispatcher.service

sudo tee /etc/NetworkManager/dispatcher.d/99-homelab-sync-ip > /dev/null <<'EOF'
#!/bin/bash
IFACE="$1"
ACTION="$2"

if [ "$IFACE" != "wlp3s0" ]; then
  exit 0
fi

case "$ACTION" in
  up|dhcp4-change|connectivity-change)
    for i in $(seq 1 15); do
      IP_ADDR=$(ip -4 -o addr show dev wlp3s0 scope global | awk '{print $4}' | cut -d/ -f1 | head -n1)
      HAS_GW=$(ip route show default dev wlp3s0)
      if [ -n "$IP_ADDR" ] && [ -n "$HAS_GW" ]; then
        resolvectl flush-caches 2>/dev/null || true
        logger -t homelab-sync "Wi-Fi kost/kampus aktif ($IP_ADDR), menjalankan homelab-sync-ip.sh"
        /usr/local/bin/homelab-sync-ip.sh
        exit 0
      fi
      sleep 1
    done
    logger -t homelab-sync "Timeout menunggu IPv4/gateway di wlp3s0"
    ;;
esac
EOF

sudo chmod 755 /etc/NetworkManager/dispatcher.d/99-homelab-sync-ip
sudo chown root:root /etc/NetworkManager/dispatcher.d/99-homelab-sync-ip
Pastikan juga kedua profil Wi-Fi (kampus dan kost) memiliki autoconnect=yes agar perpindahan jaringan berlangsung otomatis tanpa intervensi manual:

Bash
nmcli -f NAME,AUTOCONNECT,AUTOCONNECT-PRIORITY connection show
Verifikasi: Jalankan sudo nmcli device reapply wlp3s0, lalu cek journalctl -t homelab-sync -n 5 --no-pager dan pastikan muncul log Wi-Fi kost/kampus aktif (...), menjalankan homelab-sync-ip.sh.

Segarkan Container & Akses Portal Menggunakan IP Wi-Fi Kost
Muat ulang wings dan status-monitor agar membaca jaringan host terbaru, lalu akses portal gateway memakai alamat IP baru Wi-Fi kost (menggantikan 10.80.0.75):

Bash
sudo systemctl restart wings
cd ~/homelab/status-page && docker compose restart
Verifikasi: Buka http://<IP_WIFI_KOST> dan http://<IP_WIFI_KOST>:8090 dari browser perangkat yang tersambung ke Wi-Fi kost yang sama; label Host: di bagian atas portal menampilkan IP Wi-Fi kost dan seluruh indikator status berwarna hijau.

Gunakan cara lainnya

Ubuntu Server secara bawaan menggunakan Netplan (systemd-networkd) dan wpa_supplicant sebagai pengelola jaringan, bukan NetworkManager—sehingga perintah nmcli maupun dispatcher NetworkManager tidak berjalan saat berpindah lokasi.

Gunakan metode bawaan Ubuntu Server dengan mendaftarkan beberapa SSID Wi-Fi (kost dan kampus) langsung di Netplan, lalu pasang layanan systemd watcher yang memantau perubahan IPv4 pada wlp3s0 secara terus-menerus untuk memicu skrip sinkronisasi homelab.

1. Daftarkan Wi-Fi Kost & Kampus di Konfigurasi Netplan
Cadangkan berkas Netplan lama agar tidak terjadi bentrok konfigurasi:

Bash
sudo mkdir -p /etc/netplan/backup
sudo cp /etc/netplan/*.yaml /etc/netplan/backup/ 2>/dev/null || true
cat /etc/netplan/backup/*.yaml
(Periksa apakah di berkas lama terdapat pengaturan khusus seperti ethernets atau Wi-Fi kampus agar bisa digabungkan).

Buat berkas konfigurasi Netplan multi-SSID (/etc/netplan/50-homelab-wifi.yaml):

Bash
sudo tee /etc/netplan/50-homelab-wifi.yaml > /dev/null <<'EOF'
network:
  version: 2
  renderer: networkd
  wifis:
    wlp3s0:
      dhcp4: true
      optional: true
      access-points:
        "NAMA_WIFI_KOST":
          password: "PASSWORD_WIFI_KOST"
        "NAMA_WIFI_KAMPUS":
          password: "PASSWORD_WIFI_KAMPUS"
EOF
(Ganti NAMA_WIFI_KOST, PASSWORD_WIFI_KOST, NAMA_WIFI_KAMPUS, dan PASSWORD_WIFI_KAMPUS sesuai kredensial masing-masing jaringan; jika Wi-Fi kampus tidak memakai kata sandi, hapus baris password: di bawah nama Wi-Fi kampus dan tulis "NAMA_WIFI_KAMPUS": {}).

Sesuaikan izin berkas dan terapkan Netplan:

Bash
sudo chmod 600 /etc/netplan/*.yaml
sudo netplan generate
sudo netplan apply
sudo resolvectl flush-caches
Verifikasi: Jalankan ip -4 addr show wlp3s0 dan ping -c 3 1.1.1.1; antarmuka wlp3s0 menampilkan IP lokal jaringan kost (192.168.x.x atau 10.x.x.x) dan ping membalas paket dengan 0% packet loss.

2. Buat Skrip Pemantau IP Berkelanjutan (homelab-ip-watcher.sh)
Alih-alih mengandalkan event dispatcher yang sering terpanggil sebelum proses DHCP selesai, buat skrip pemantau ringan yang mengecek IP aktif pada wlp3s0 setiap 5 detik dan langsung menjalankan sinkronisasi begitu mendeteksi IP baru:

Bash
sudo tee /usr/local/bin/homelab-ip-watcher.sh > /dev/null <<'EOF'
#!/usr/bin/env bash

IFACE="wlp3s0"
STATE_FILE="/var/tmp/homelab-last-ip"
SYNC_SCRIPT="/usr/local/bin/homelab-sync-ip.sh"
NO_IP_COUNT=0

while true; do
    CURRENT_IP=$(ip -4 -o addr show dev "$IFACE" scope global 2>/dev/null | awk '{print $4}' | cut -d/ -f1 | head -n1)
    HAS_GW=$(ip route show default dev "$IFACE" 2>/dev/null)

    if [ -n "$CURRENT_IP" ] && [ -n "$HAS_GW" ]; then
        NO_IP_COUNT=0
        LAST_IP=""
        [ -f "$STATE_FILE" ] && LAST_IP=$(cat "$STATE_FILE")

        if [ "$CURRENT_IP" != "$LAST_IP" ]; then
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Perubahan IP terdeteksi di $IFACE: ${LAST_IP:-none} -> $CURRENT_IP"
            resolvectl flush-caches 2>/dev/null || true

            if [ -x "$SYNC_SCRIPT" ]; then
                "$SYNC_SCRIPT"
            fi

            systemctl restart wings 2>/dev/null || true
            if [ -f /home/evankece325/homelab/status-page/docker-compose.yml ]; then
                docker compose -f /home/evankece325/homelab/status-page/docker-compose.yml restart 2>/dev/null || true
            fi

            echo "$CURRENT_IP" > "$STATE_FILE"
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Sinkronisasi selesai untuk IP $CURRENT_IP"
        fi
    else
        NO_IP_COUNT=$((NO_IP_COUNT + 1))
        # Jika 30 detik (6 siklus) tanpa IP/gateway, segarkan DHCP via systemd-networkd
        if [ "$NO_IP_COUNT" -ge 6 ]; then
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Koneksi $IFACE terputus, menyegarkan konfigurasi networkd..."
            networkctl reconfigure "$IFACE" 2>/dev/null || true
            NO_IP_COUNT=0
        fi
    fi

    sleep 5
done
EOF

sudo chmod +x /usr/local/bin/homelab-ip-watcher.sh
Verifikasi: Jalankan ls -l /usr/local/bin/homelab-ip-watcher.sh dan pastikan berkas memiliki izin eksekusi (-rwxr-xr-x).

3. Jalankan Pemantau IP sebagai Service systemd
Daftarkan skrip pemantau di atas ke systemd agar otomatis berjalan sejak laptop dinyalakan dan langsung menyinkronkan konfigurasi ke IP Wi-Fi kost saat ini:

Bash
sudo tee /etc/systemd/system/homelab-ip-watcher.service > /dev/null <<'EOF'
[Unit]
Description=Pemantau Otomatis Perubahan IP Wi-Fi Homelab
After=network-online.target docker.service
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/homelab-ip-watcher.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now homelab-ip-watcher.service
Verifikasi: Jalankan sudo systemctl status homelab-ip-watcher.service --no-pager dan journalctl -u homelab-ip-watcher.service -n 10 --no-pager; status layanan tampil active (running) dan log mencatat Sinkronisasi selesai untuk IP <IP_WIFI_KOST>.

4. Uji Akses Layanan dengan IP Wi-Fi Kost
Catat IP baru yang tertera pada ip -4 addr show wlp3s0, lalu buka browser pada perangkat lain yang terhubung ke Wi-Fi kost yang sama untuk mengakses http://<IP_WIFI_KOST> (Homelab Gateway), http://<IP_WIFI_KOST>:8080 (Pterodactyl Panel), dan http://<IP_WIFI_KOST>:8090 (Status Monitor).

Verifikasi: Halaman portal gateway langsung terbuka menggunakan IP Wi-Fi kost dan seluruh indikator status layanan tampil aktif.

Ingat kita sudah membuat ini kemarin

Netplan membaca seluruh berkas .yaml di dalam /etc/netplan secara berurutan dari angka terkecil hingga terbesar (00-installer-config.yaml → 90-lan.yaml → 99-wifi.yaml), sehingga pengaturan Wi-Fi yang aktif selalu ditentukan oleh 99-wifi.yaml. Saat laptop berpindah dari kampus ke kost tanpa restart, wpa_supplicant sering tetap menahan koneksi lama sebelum dipaksa memperbarui lease DHCP router kost.   
f0bb23be-9fe3-430a-89f2-29ccdeaf870d

1. Bersihkan Folder backup & Periksa Isi 99-wifi.yaml
Hapus folder backup di dalam /etc/netplan (agar tidak ikut dipindai Netplan) serta lihat isi 99-wifi.yaml dan 90-lan.yaml yang sudah dibuat sebelumnya:   
f0bb23be-9fe3-430a-89f2-29ccdeaf870d

Bash
sudo rm -rf /etc/netplan/backup /etc/netplan/50-homelab-wifi.yaml
sudo cat /etc/netplan/99-wifi.yaml
sudo cat /etc/netplan/90-lan.yaml
Verifikasi: Terminal menampilkan struktur YAML dari 99-wifi.yaml (berisi nama interface Wi-Fi, biasanya wlp3s0, dan daftar access-points) serta 90-lan.yaml.

2. Gabungkan SSID Wi-Fi Kost & Kampus di 99-wifi.yaml
Buka /etc/netplan/99-wifi.yaml menggunakan nano untuk memastikan SSID Wi-Fi kost beserta regulatory-domain: "ID" (agar seluruh kanal 2.4 GHz dan 5 GHz router di Indonesia terbaca penuh) sudah terdaftar di dalamnya:

Bash
sudo nano /etc/netplan/99-wifi.yaml
Sesuaikan isinya agar menyerupai susunan berikut (pertahankan nama SSID kampus yang sudah ada di dalamnya dan tambahkan SSID kost):

YAML
(Jika Wi-Fi kampus terbuka tanpa kata sandi, cukup tulis "NAMA_WIFI_KAMPUS": {} tanpa baris password:).
Simpan berkas (Ctrl + O, Enter, Ctrl + X).

3. Terapkan 99-wifi.yaml & Segarkan DHCP wlp3s0
Jalankan perintah berikut untuk menerapkan perubahan Netplan sekaligus memaksa wlp3s0 melepas IP kampus dan meminta IP baru dari router kost:

Bash
sudo chmod 600 /etc/netplan/*.yaml
sudo netplan generate
sudo netplan apply
sudo networkctl reconfigure wlp3s0
sudo resolvectl flush-caches
Periksa apakah IP Wi-Fi kost dan akses internet sudah masuk:

Bash
ip -4 addr show wlp3s0
ping -c 3 1.1.1.1 && ping -c 3 google.com
Verifikasi: wlp3s0 memperoleh alamat IPv4 lokal jaringan kost (192.168.x.x atau 10.x.x.x) dan kedua perintah ping membalas paket dengan 0% packet loss.

4. Sinkronkan IP Kost ke Pterodactyl, Nextcloud, & Dashboard
Setelah koneksi internet kembali aktif, jalankan skrip sinkronisasi IP yang sudah terpasang agar seluruh layanan homelab langsung mengikuti IP Wi-Fi kost:

Bash
sudo /usr/local/bin/homelab-sync-ip.sh
sudo systemctl restart wings
cd ~/homelab/status-page && docker compose restart
Jika skrip otomatis belum terpicu saat berpindah Wi-Fi berikutnya, aktifkan networkd-dispatcher agar menjalankan /usr/local/bin/homelab-sync-ip.sh setiap kali status wlp3s0 berubah menjadi routable:

Bash
sudo apt-get update && sudo apt-get install -y networkd-dispatcher
sudo mkdir -p /etc/networkd-dispatcher/routable.d
sudo tee /etc/networkd-dispatcher/routable.d/50-homelab-sync > /dev/null <<'EOF'
#!/bin/bash
if [ "$IFACE" = "wlp3s0" ]; then
    resolvectl flush-caches 2>/dev/null || true
    /usr/local/bin/homelab-sync-ip.sh
    systemctl restart wings 2>/dev/null || true
    docker compose -f /home/evankece325/homelab/status-page/docker-compose.yml restart 2>/dev/null || true
fi
EOF
sudo chmod +x /etc/networkd-dispatcher/routable.d/50-homelab-sync
sudo systemctl enable --now networkd-dispatcher
Verifikasi: Akses http://<IP_WIFI_KOST> (Homelab Gateway), http://<IP_WIFI_KOST>:8080 (Pterodactyl Panel), dan http://<IP_WIFI_KOST>:8090 (Status Monitor) dari perangkat lain di Wi-Fi kost yang sama; seluruh layanan langsung terbuka normal dengan IP kost yang baru.

Penyebabnya terlihat pada isi berkas /etc/netplan/99-wifi.yaml: di bawah bagian access-points:, baru terdaftar Wi-Fi kampus ("MHS-PNM"), sedangkan nama dan kata sandi Wi-Fi kost belum ditambahkan sehingga wlp3s0 tidak memiliki jaringan tujuan saat berada di kost.   
d1124858-4fb0-486c-b594-ff22303ddc9b.jpg

Cek Nama SSID Wi-Fi Kost yang Terdeteksi
Jalankan perintah berikut di terminal untuk memastikan nama SSID Wi-Fi kost terbaca persis sesuai huruf besar dan kecilnya:

Bash
sudo ip link set wlp3s0 up
sudo iw dev wlp3s0 scan | grep "SSID:"
Verifikasi: Nama jaringan Wi-Fi kost muncul di daftar hasil pemindaian terminal.

Tambahkan Wi-Fi Kost ke /etc/netplan/99-wifi.yaml
Buka berkas konfigurasi Wi-Fi menggunakan nano:

Bash
sudo nano /etc/netplan/99-wifi.yaml
Tambahkan SSID dan password Wi-Fi kost tepat di bawah entri "MHS-PNM" (pertahankan "MHS-PNM" agar tetap otomatis tersambung saat kembali ke kampus):   
d1124858-4fb0-486c-b594-ff22303ddc9b.jpg

YAML
(Gunakan spasi biasa agar indentasi sejajar persis dengan "MHS-PNM", jangan gunakan tombol Tab. Jika Wi-Fi kost tidak memakai password, tulis "NAMA_WIFI_KOST": {} tanpa baris password:).
Simpan berkas dengan menekan Ctrl + O, Enter, lalu Ctrl + X.
Verifikasi: Jalankan sudo cat /etc/netplan/99-wifi.yaml dan pastikan kedua blok Wi-Fi ("MHS-PNM" dan Wi-Fi kost) memiliki jarak spasi kiri yang sama.

Terapkan Konfigurasi Netplan & Uji Koneksi Internet
Jalankan perintah berikut untuk menerapkan perubahan Netplan, membersihkan cache DNS lama kampus, dan mengecek IP baru dari router kost:

Bash
sudo chmod 600 /etc/netplan/99-wifi.yaml
sudo netplan apply
sudo resolvectl flush-caches
ip -4 addr show wlp3s0
ping -c 3 1.1.1.1 && ping -c 3 google.com
Verifikasi: Baris inet pada wlp3s0 menampilkan IP lokal jaringan kost (192.168.x.x atau 10.x.x.x) dan ping ke google.com membalas paket dengan 0% packet loss.

Sinkronkan IP Kost ke Pterodactyl, Nextcloud, & Dashboard
Setelah internet aktif, jalankan skrip sinkronisasi IP agar seluruh layanan homelab langsung memperbarui alamat ke IP Wi-Fi kost:

Bash
sudo /usr/local/bin/homelab-sync-ip.sh
sudo systemctl restart wings
cd ~/homelab/status-page && docker compose restart
Verifikasi: Akses http://<IP_WIFI_KOST> (Homelab Gateway) dan http://<IP_WIFI_KOST>:8090 (Status Monitor) dari perangkat lain yang terhubung ke Wi-Fi kost yang sama; seluruh status layanan tampil online dengan IP kost yang baru.

saya tidak bisa mengakses seluruh modul serverku

Seluruh modul tidak bisa diakses karena perpindahan dari Wi-Fi kampus (10.80.0.75) ke Wi-Fi kost mengubah alamat IP lokal laptop server, sementara browser, file hosts Windows, dan konfigurasi layanan masih mengarah ke IP kampus lama (atau tertahan oleh fitur AP Isolation router kost).

Cek Alamat IP Baru Wi-Fi Kost pada Laptop Server
Jalankan perintah berikut di terminal Ubuntu Server untuk memastikan antarmuka wlp3s0 sudah terhubung ke Wi-Fi kost dan melihat alamat IP barunya:

Bash
ip -4 addr show wlp3s0
ping -c 2 1.1.1.1
Catat alamat IPv4 baru yang muncul setelah kata inet (misalnya 192.168.1.15). Jika inet belum muncul, terapkan ulang Netplan dengan sudo netplan apply && sudo resolvectl flush-caches.
Verifikasi: Terminal menampilkan baris inet dengan IP jaringan kost dan perintah ping berhasil dengan 0% packet loss.

Jalankan Sinkronisasi IP & Muat Ulang Seluruh Layanan Homelab
Perbarui konfigurasi Pterodactyl Panel, Wings, Nextcloud, dan status-monitor agar mengikuti IP Wi-Fi kost yang baru:

Bash
sudo /usr/local/bin/homelab-sync-ip.sh
sudo systemctl restart wings
cd ~/homelab/status-page && docker compose restart
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Seluruh container utama (pterodactyl, nextcloud, nginx-proxy-manager, status-monitor) tampil berstatus Up.

Sambungkan Laptop Utama ke Wi-Fi Kost yang Sama & Akses IP Baru
Pastikan laptop utama tidak sedang menggunakan paket data seluler dan terhubung ke SSID Wi-Fi kost yang sama dengan laptop server, lalu buka alamat berikut di browser (ganti <IP_WIFI_KOST> dengan IP yang didapat pada Langkah 1):

Homelab Gateway: http://<IP_WIFI_KOST>

Pterodactyl Panel: http://<IP_WIFI_KOST>:8080

Nextcloud Storage: http://<IP_WIFI_KOST>:8081

Realtime Status Monitor: http://<IP_WIFI_KOST>:8090

Jika memakai alamat .homelab.local, buka Notepad sebagai Administrator di Windows, edit C:\Windows\System32\drivers\etc\hosts, dan ganti 10.80.0.75 menjadi <IP_WIFI_KOST>:

Plaintext
<IP_WIFI_KOST> panel.homelab.local cloud.homelab.local status.homelab.local
Verifikasi: Halaman TRPL Homelab Gateway terbuka di browser laptop utama dan menampilkan Host: <IP_WIFI_KOST> di bagian kanan atas.

Perbarui Forward IP pada Nginx Proxy Manager
Buka http://<IP_WIFI_KOST>:81 → Hosts → Proxy Hosts, lalu ubah kolom Forward Hostname / IP pada entri panel.homelab.local, cloud.homelab.local, dan status.homelab.local dari 10.80.0.75 menjadi 172.17.0.1 (jembatan internal Docker host agar tidak perlu diubah lagi setiap kali berpindah lokasi Wi-Fi).
Verifikasi: Membuka [http://panel.homelab.local](http://panel.homelab.local), [http://cloud.homelab.local](http://cloud.homelab.local), dan [http://status.homelab.local](http://status.homelab.local) langsung memuat setiap layanan tanpa galat 502 Bad Gateway.

Uji AP Isolation Router Kost Jika Koneksi Masih Timed Out
Apabila Langkah 1–3 sudah selesai tetapi ping <IP_WIFI_KOST> dari laptop utama tetap gagal (Request timed out), router Wi-Fi kost mengaktifkan AP/Client Isolation yang memblokir komunikasi antar-perangkat di satu Wi-Fi. Sebagai solusinya, hubungkan kedua laptop melalui Hotspot HP (tambahkan SSID hotspot ke /etc/netplan/99-wifi.yaml) atau sambungkan keduanya langsung memakai kabel LAN (enp2s0 sudah aktif otomatis di 90-lan.yaml).
Verifikasi: Perintah ping <IP_SERVER_BARU> dari terminal laptop utama langsung mendapat balasan paket (Reply from ...).

Koneksi internet laptop server sudah aktif di jaringan Wi-Fi kost dengan alamat IP 192.168.1.105. Agar seluruh modul dapat dibuka dari laptop utamamu, sinkronkan IP baru tersebut ke konfigurasi layanan homelab dan perbarui alamat aksesnya.   
image_2b5614.png

Jalankan Skrip Sinkronisasi IP & Muat Ulang Layanan di Terminal Server
Jalankan perintah berikut pada terminal Ubuntu Server untuk memperbarui IP di Pterodactyl Panel, Wings, Nextcloud, dan status-monitor:

Bash
sudo /usr/local/bin/homelab-sync-ip.sh
sudo systemctl restart wings
cd ~/homelab/status-page && docker compose restart
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Skrip selesai tanpa galat dan seluruh container utama (pterodactyl, nextcloud, nginx-proxy-manager, status-monitor) berstatus Up.

Buka Seluruh Modul Menggunakan IP 192.168.1.105 di Laptop Utama
Pastikan laptop utamamu terhubung ke Wi-Fi kost yang sama (bukan paket data/hotspot lain), lalu akses modul menggunakan IP baru berikut:

Homelab Gateway: [http://192.168.1.105](http://192.168.1.105)

Pterodactyl Panel: [http://192.168.1.105:8080](http://192.168.1.105:8080)

Nextcloud Storage: [http://192.168.1.105:8081](http://192.168.1.105:8081)

Realtime Status Monitor: [http://192.168.1.105:8090](http://192.168.1.105:8090)

Nginx Proxy Manager: [http://192.168.1.105:81](http://192.168.1.105:81)

Verifikasi: Halaman TRPL Homelab Gateway terbuka di browser dan menampilkan Host: 192.168.1.105 di bagian kanan atas.

Perbarui Berkas hosts Windows & Forward IP Nginx Proxy Manager
Jika menggunakan alamat .homelab.local, buka Notepad sebagai Administrator di Windows, edit berkas C:\Windows\System32\drivers\etc\hosts, lalu ubah baris IP lama (10.80.0.75) menjadi 192.168.1.105:

Plaintext
192.168.1.105 panel.homelab.local cloud.homelab.local status.homelab.local
Buka juga [http://192.168.1.105:81](http://192.168.1.105:81) → Hosts → Proxy Hosts, lalu ganti kolom Forward Hostname / IP pada ketiga domain .local tersebut menjadi 172.17.0.1 agar tidak perlu diubah lagi saat berpindah jaringan.
Verifikasi: Alamat [http://panel.homelab.local](http://panel.homelab.local), [http://cloud.homelab.local](http://cloud.homelab.local), dan [http://status.homelab.local](http://status.homelab.local) terbuka normal tanpa galat koneksi.

Uji Konektivitas Antar-Perangkat Jika Browser Tetap Timed Out
Apabila seluruh langkah di atas sudah berjalan tetapi browser di laptop utama tetap gagal memuat halaman, buka Command Prompt di Windows lalu jalankan ping 192.168.1.105. Jika muncul Request timed out, router Wi-Fi kost mengaktifkan fitur AP Isolation yang memblokir komunikasi langsung antar-perangkat di satu Wi-Fi—gunakan sambungan kabel LAN langsung antar-laptop atau hubungkan kedua laptop ke Hotspot HP yang sama (daftarkan SSID hotspot ke /etc/netplan/99-wifi.yaml).
Verifikasi: Perintah ping 192.168.1.105 dari Windows membalas paket dengan 0% loss.

Sinkronisasi IP ke jaringan Wi-Fi kost (192.168.1.105) berhasil dijalankan dan seluruh container homelab (ptero-panel, status-monitor, nc-app, npm, Proxy TRPL pada port 25565/19132, serta TRPL Survival pada port 25555) sudah kembali berjalan aktif dengan status Up.   
image_2b5920.png

Lakukan langkah verifikasi berikut dari laptop utamamu untuk memastikan seluruh antarmuka dapat diakses:

Buka Seluruh Layanan Menggunakan IP Wi-Fi Kost (192.168.1.105)
Pastikan laptop utamamu terhubung ke SSID Wi-Fi kost yang sama dengan laptop server (bukan paket data seluler), lalu buka alamat berikut di browser:

Homelab Gateway: [http://192.168.1.105](http://192.168.1.105)

Pterodactyl Panel: [http://192.168.1.105:8080](http://192.168.1.105:8080)

Nextcloud Storage: [http://192.168.1.105:8081](http://192.168.1.105:8081)

Realtime Status Monitor: [http://192.168.1.105:8090](http://192.168.1.105:8090)

Nginx Proxy Manager: [http://192.168.1.105:81](http://192.168.1.105:81)

Verifikasi: Halaman TRPL Homelab Gateway terbuka dan menampilkan Host: 192.168.1.105 di pojok kanan atas, serta kartu Proxy TRPL dan TRPL Survival tampil berdampingan dengan status running lengkap dengan angka TPS, CPU, RAM, dan Network.

Perbarui Pemetaan Domain .homelab.local di Windows & Nginx Proxy Manager
Jika ingin tetap mengakses tanpa nomor port menggunakan domain lokal:

Buka Notepad sebagai Administrator di Windows → buka C:\Windows\System32\drivers\etc\hosts → ubah baris IP kampus lama (10.80.0.75) menjadi 192.168.1.105:

Plaintext
192.168.1.105 panel.homelab.local cloud.homelab.local status.homelab.local
Buka [http://192.168.1.105:81](http://192.168.1.105:81) → Hosts → Proxy Hosts, lalu ubah kolom Forward Hostname / IP pada ketiga domain tersebut menjadi 172.17.0.1 agar otomatis mengikuti jembatan jaringan internal Docker saat berpindah Wi-Fi.

Verifikasi: Membuka [http://panel.homelab.local](http://panel.homelab.local), [http://cloud.homelab.local](http://cloud.homelab.local), dan [http://status.homelab.local](http://status.homelab.local) langsung memuat antarmuka masing-masing layanan tanpa galat 502 Bad Gateway.

Uji Koneksi Minecraft & Notifikasi Bot Discord

Di klien Minecraft Java, sambungkan ke 192.168.1.105:25565; di Minecraft Bedrock, isi Server Address 192.168.1.105 dan Port 19132.

Ketik !status dan !mc di Discord untuk memastikan bot sudah memperbarui alamat IP aktif ke 192.168.1.105.

Verifikasi: Karakter berhasil masuk ke dunia TRPL Survival melalui proxy dan bot Discord menampilkan IP Wi-Fi Aktif: 192.168.1.105 beserta status kedua server.

Atasi AP Isolation Router Kost Jika Browser Windows Masih Timed Out
Apabila seluruh layanan di server sudah Up tetapi browser Windows tetap gagal memuat halaman dan perintah ping 192.168.1.105 di Command Prompt menghasilkan Request timed out, berarti router Wi-Fi kost memblokir komunikasi langsung antar-perangkat (AP Isolation). Hubungkan kedua laptop secara langsung memakai kabel LAN (enp2s0) atau manfaatkan URL tunnel Cloudflare yang sudah berjalan (quick-tunnel / cloudflared-status) di server.   
image_2b5920.png

Verifikasi: Perintah ping 192.168.1.105 di Command Prompt Windows membalas paket (Reply from 192.168.1.105) dengan 0% loss.

sudah berhasil, ternyata tadi ada kesalahan penulisan pada ip. sekarang ngapain?

Karena sinkronisasi IP kost (192.168.1.105) dan telemetri dashboard sudah berjalan, langkah berikutnya adalah menyelesaikan Modul 4 (menghubungkan jalur pemain dari Proxy TRPL ke TRPL Survival, mengaktifkan Bedrock Cross-Play, serta mengunci domain lokal di Nginx Proxy Manager) sebelum masuk ke Modul 5 (akses publik untuk teman di luar Wi-Fi kost).

1. Hubungkan Jalur Pemain Proxy TRPL → TRPL Survival
Pastikan pemain yang masuk ke port 25565 (Proxy TRPL) langsung diteruskan ke dunia TRPL Survival (25555) tanpa galat autentikasi:

Salin forwarding.secret dari Proxy TRPL ke TRPL Survival:
Jalankan perintah berikut di terminal Ubuntu Server untuk membaca kunci rahasia Velocity dan mengecek lokasi berkas konfigurasi Paper:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
sudo cat "$PROXY_VOL/forwarding.secret" && echo ""
Buka [http://192.168.1.105:8080](http://192.168.1.105:8080) → Servers → TRPL Survival → Files → config/paper-global.yml, lalu sesuaikan bagian proxies.velocity menggunakan teks kunci yang muncul di terminal:

YAML
Pastikan juga di server.properties milik TRPL Survival tertulis online-mode=false dan server-port=25555.

Arahkan velocity.toml di Proxy TRPL ke IP Bridge Docker (172.17.0.1:25555):
Buka Proxy TRPL → Files → velocity.toml, lalu pastikan pengaturan berikut terpasang agar tidak terpengaruh saat IP Wi-Fi berubah antara kost dan kampus:

Ini, TOML
bind = "0.0.0.0:25565"
online-mode = true
player-info-forwarding-mode = "modern"

[servers]
survival = "172.17.0.1:25555"
try = ["survival"]
Restart kedua server (TRPL Survival lalu Proxy TRPL) dari Pterodactyl Panel.

Verifikasi: Masuk menggunakan klien Minecraft Java ke 192.168.1.105:25565; karakter langsung masuk ke dunia TRPL Survival dan nama pemain muncul di dashboard :8090.

2. Aktifkan Cross-Play Minecraft Bedrock (GeyserMC + Floodgate)
Pasang Geyser-Velocity dan Floodgate-Velocity pada Proxy TRPL agar pemain HP/Windows Bedrock dapat bergabung lewat port 19132:

Unduh plugin ke direktori Proxy TRPL dan izinkan port 19132 di firewall:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
sudo mkdir -p "$PROXY_VOL/plugins"
sudo curl -fL "https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/velocity" -o "$PROXY_VOL/plugins/Geyser-Velocity.jar"
sudo curl -fL "https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/velocity" -o "$PROXY_VOL/plugins/floodgate-velocity.jar"
sudo chown -R pterodactyl:pterodactyl "$PROXY_VOL/plugins"
sudo ufw allow 19132/udp
sudo ufw allow 19132/tcp
Restart Proxy TRPL sekali dari panel agar folder plugins/Geyser-Velocity/ terbentuk.

Ubah mode autentikasi Geyser ke floodgate:

Bash
sudo sed -i 's/auth-type: online/auth-type: floodgate/' "$PROXY_VOL/plugins/Geyser-Velocity/config.yml"
Restart Proxy TRPL kembali.

Verifikasi: Buka Minecraft Bedrock di HP/PC yang terhubung ke Wi-Fi kost, tambahkan server 192.168.1.105 dengan Port 19132, dan pastikan karakter masuk ke dunia yang sama dengan pemain Java.

3. Kunci Domain Lokal .homelab.local di Nginx Proxy Manager
Agar domain rapi tanpa port tetap berfungsi otomatis setiap kali berpindah lokasi Wi-Fi:

Atur Forward IP ke 172.17.0.1 di Nginx Proxy Manager:
Buka [http://192.168.1.105:81](http://192.168.1.105:81) → Hosts → Proxy Hosts, lalu buat atau perbarui tiga entri berikut:

panel.homelab.local → http → 172.17.0.1 port 8080 (aktifkan Websockets Support)

cloud.homelab.local → http → 172.17.0.1 port 8081

status.homelab.local → http → 172.17.0.1 port 8090 (aktifkan Websockets Support)

Perbarui berkas hosts di laptop utama (Windows):
Buka Notepad sebagai Administrator → edit C:\Windows\System32\drivers\etc\hosts → ganti baris IP lama menjadi 192.168.1.105 panel.homelab.local cloud.homelab.local status.homelab.local.

Verifikasi: Buka [http://192.168.1.105](http://192.168.1.105), klik tombol Mode: IP & Port di pojok kanan atas hingga berubah menjadi Mode: Domain .local, lalu klik kartu layanan untuk memastikan terbuka tanpa nomor port.

4. Persiapan Modul 5 (Operasional 24 Jam & Akses Publik Luar Kost)
Setelah seluruh pengujian lokal di atas lancar, ada dua penyempurnaan operasional yang bisa langsung dikerjakan berikutnya:

Mencegah laptop tidur saat layar ditutup: Mengatur HandleLidSwitch=ignore di /etc/systemd/logind.conf agar server tetap berjalan saat layar laptop ditutup di kamar kost.

Membuka akses server untuk teman dari luar jaringan kost: Menyiapkan jalur tunneling (seperti playit.gg pada Proxy TRPL atau Cloudflare Tunnel) agar teman dari jaringan internet lain bisa masuk ke server Minecraft tanpa perlu mengatur port-forwarding pada router kost.

Bagian mana yang ingin kamu kerjakan lebih dulu—menguji koneksi Java/Bedrock pada Proxy TRPL atau langsung menyiapkan akses publik untuk teman dari luar Wi-Fi kost?

tunggu, ini nodeku belum menyala dan koneksi ke server masih terputus

Node Pterodactyl (wings) yang mati dan koneksi ke server yang terputus setelah berpindah Wi-Fi ke IP 192.168.1.105 disebabkan oleh dua hal yang belum sinkron: berkas konfigurasi /etc/pterodactyl/config.yml (atau remote: di dalamnya) masih menyimpan IP kampus lama (10.80.0.75), atau port daemon Wings (8082/8443) belum mengizinkan trafik internal dari Docker ke host.

Periksa Status Layanan wings & Penyebab Error di Terminal Server
Jalankan perintah berikut di terminal Ubuntu Server untuk melihat alasan pasti mengapa daemon wings berhenti atau gagal terhubung ke panel:

Bash
sudo systemctl status wings --no-pager -l
sudo journalctl -u wings -n 25 --no-pager
Verifikasi: Terminal menampilkan log wings; perhatikan jika muncul baris failed to connect to panel, x509: certificate, atau bind: address already in use.

Sinkronkan Alamat remote & allowed_origins di /etc/pterodactyl/config.yml
Pastikan wings menghubungi Pterodactyl Panel memakai jembatan internal Docker ([http://127.0.0.1:8080](http://127.0.0.1:8080)) agar tidak terpengaruh perubahan IP Wi-Fi, serta mengizinkan asal koneksi dari IP Wi-Fi kost (192.168.1.105):

Bash
sudo grep -E 'remote:|allowed_origins|port:' /etc/pterodactyl/config.yml
sudo sed -i 's|^remote:.*|remote: http://127.0.0.1:8080|' /etc/pterodactyl/config.yml
Buka juga [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) di browser → klik Main Node → tab Settings, pastikan kolom FQDN terisi 192.168.1.105 (dan Communicate Over SSL dipilih Use HTTP Connection jika tidak memakai domain HTTPS), lalu klik Save Changes.
Verifikasi: Jalankan sudo grep '^remote:' /etc/pterodactyl/config.yml dan pastikan outputnya remote: [http://127.0.0.1:8080](http://127.0.0.1:8080).

Izinkan Port Daemon Wings di Firewall UFW & Jalankan Ulang wings
Cek nomor port daemon Wings di /etc/pterodactyl/config.yml (biasanya 8082 atau 8443), izinkan di UFW agar browser di laptop utama bisa membuka konsol dan telemetri Wings secara langsung, lalu nyalakan ulang layanan wings:

Bash
WINGS_PORT=$(sudo awk '/^api:/{flag=1;next}/^[a-z]/{flag=0}flag && /port:/{print $2;exit}' /etc/pterodactyl/config.yml)
echo "Port Daemon Wings: $WINGS_PORT"
sudo ufw allow "${WINGS_PORT}/tcp"
sudo systemctl restart wings
sudo systemctl is-active wings
Verifikasi: Terminal mencetak active dan perintah sudo ss -tulnp | grep "$WINGS_PORT" menunjukkan proses wings sedang LISTEN.

Perbarui Halaman Panel & Portal Gateway
Muat ulang halaman [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) dan portal utama [http://192.168.1.105](http://192.168.1.105).
Verifikasi: Ikon hati di sebelah Main Node pada Pterodactyl Panel berubah menjadi hijau berdenyut, kartu Node & Wings di portal menampilkan 1/1 Online, dan tab Console pada server Minecraft terhubung tanpa pesan Connection lost.

(Jika perintah sudo journalctl -u wings -n 25 --no-pager di Langkah 1 menampilkan pesan error tertentu yang berbeda, kirimkan cuplikan atau foto layarnya agar bisa langsung diperbaiki).

Node Pterodactyl (wings) dan konsol TRPL Survival sudah terhubung penuh dengan status menyala, dan status-monitor (172.25.0.2) aktif mengambil data TPS/MSPT lewat RCON (0.0.0.0:25575) setiap 15 detik.   
Screenshot 2026-12-08 182322.png

Tampilan konsol TRPL Survival dibanjiri baris Thread RCON Client /172.25.0.2 started dan shutting down karena fungsi fetch_server_tps_rcon() membuka lalu menutup koneksi TCP baru setiap kali mengecek /tps dan /mspt. Kamu bisa meredam spam log RCON tersebut dengan mempertahankan satu koneksi TCP persisten di main.py, lalu melanjutkan ke penyambungan Proxy TRPL dan Bedrock Cross-Play.   
Screenshot 2026-12-08 182322.png

1. Hentikan Spam Log RCON pada Konsol TRPL Survival
Perbarui ~/homelab/status-page/main.py agar status-monitor menjaga satu sesi TCP RCON tetap terbuka alih-alih menyambung dan memutus koneksi berulang kali setiap 15 detik:

Bash
python3 - <<'EOF'
path = "/home/evankece325/homelab/status-page/main.py"
with open(path, "r", encoding="utf-8") as f:
    code = f.read()

old_block = '''async def send_rcon_command(host: str, port: int, password: str, command: str) -> str:
    reader, writer = await asyncio.wait_for(asyncio.open_connection(host, port), timeout=2.0)
    try:
        async def write_pkt(req_id: int, pkt_type: int, text: str):
            data = text.encode("utf-8") + b"\\x00\\x00"
            header = struct.pack("<iii", 4 + 4 + len(data), req_id, pkt_type)
            writer.write(header + data)
            await writer.drain()

        async def read_pkt():
            raw_len = await asyncio.wait_for(reader.readexactly(4), timeout=2.0)
            (pkt_len,) = struct.unpack("<i", raw_len)
            body = await asyncio.wait_for(reader.readexactly(pkt_len), timeout=2.0)
            req_id, pkt_type = struct.unpack("<ii", body[:8])
            payload = body[8:-2].decode("utf-8", errors="replace")
            return req_id, pkt_type, payload

        await write_pkt(1, 3, password)
        r_id, r_type, _ = await read_pkt()
        if r_type != 2:
            r_id, r_type, _ = await read_pkt()
        if r_id == -1:
            return ""

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 18 dari 151
FILE-INI          : part_018_dari_151.md
KATA-GLOBAL       : #68,280 s.d. #72,281 dari 650,101 kata
SHA256-ISI        : edde7807f723
ID-KELUAR         : [BATAS-018]  --> cocokkan dengan ID-MASUK di awal part_019_dari_151.md
BERLANJUT-KE      : part_019_dari_151.md (dimulai di kata global #72,282)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... r_type != 2: r_id, r_type, _ = await read_pkt() if r_id == -1: return """
AWAL-BAGIAN-BARU  : "await write_pkt(2, 2, command) _, _, output = await read_pkt() return re.sub(r"§[0-9a-fk-or]", "", output) finally: ..."
=============================================================== -->
