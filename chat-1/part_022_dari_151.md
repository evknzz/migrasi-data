<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 22 dari 151
FILE-INI          : part_022_dari_151.md
KATA-GLOBAL       : #84,427 s.d. #88,429 dari 650,101 kata (4,003 kata)
SHA256-ISI        : ad8f85364010
ID-MASUK          : [BATAS-021]  <-- cocokkan dengan ID-KELUAR di akhir part_021_dari_151.md
TERSAMBUNG-DARI   : part_021_dari_151.md (berakhir di kata global #84,426)
AKHIR-BAGIAN-LALU : "... langsung antar-laptop saat berada di kampus agar trafik game tidak melewati filter DPI router kampus."
AWAL-BAGIAN-INI   : "survival = "172.17.0.1:25555" # In what order we should try servers when a player logs ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
survival = "172.17.0.1:25555"

# In what order we should try servers when a player logs in or is kicked from a server.

try = ["survival"]

"10.80.0.73:25555" = ["survival"]

[04:21:15 INFO]: [de.miraculixx.veinminer.Veinminer] All events enabled!

[04:21:15 INFO]: [de.miraculixx.veinminer.Veinminer] Veinminer sends anonymous usage statistics once a day (versions, settings, amounts). Opt out with "metrics": false in plugins/Veinminer/settings.json

[04:21:15 INFO]: Done (21.658s)! For help, type "help"

[04:21:15 WARN]: [Essentials] You're 1 EssentialsX dev build(s) out of date!

[04:21:15 WARN]: [Essentials] Download it here: https://essentialsx.net/downloads.html

[04:21:37 INFO]: Thread RCON Client /172.25.0.2 started

[04:28:46 INFO]: Thread RCON Client /172.25.0.2 shutting down

[04:28:49 INFO]: Thread RCON Client /172.25.0.2 started

[04:28:59 INFO]: Thread RCON Client /172.25.0.2 shutting down

[04:29:01 INFO]: Thread RCON Client /172.25.0.2 started

Konfigurasi velocity.toml (survival = "172.17.0.1:25555", try = ["survival"]) dan server backend TRPL Survival (Done (21.658s)!) sudah menyala normal. Penyebab Velocity berhenti tepat setelah mencetak [connected player] Evknzz has connected dan terputus 30 detik kemudian tanpa pernah menyambung ke survival adalah protokol login Minecraft modern (1.20.2+): Velocity mengirim paket Login Success lalu menunggu balasan Login Acknowledged dari klien sebelum meneruskan pemain ke survival, tetapi paket lanjutan tersebut dibuang oleh batas MTU antar-VLAN Wi-Fi kampus (10.80.0.x ke 10.80.2.x) atau filter DPI router kampus pada port 25565.

Terapkan Penyesuaian MTU 1350 & TCP MSS Clamping 1300 pada wlp3s0
Jalankan perintah berikut di terminal Ubuntu Server untuk memaksa ukuran paket TCP maksimal 1300 byte sejak jabat tangan awal agar tidak terpotong di jaringan Wi-Fi kampus, lalu langsung uji masuk ke 10.80.0.73:25565:

Bash
sudo ip link set dev wlp3s0 mtu 1350
sudo iptables -t mangle -C POSTROUTING -o wlp3s0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1300 2>/dev/null || \
  sudo iptables -t mangle -A POSTROUTING -o wlp3s0 -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --set-mss 1300
Verifikasi: Jalankan ip link show wlp3s0 | grep mtu hingga tampil mtu 1350, lalu sambungkan Minecraft Java ke 10.80.0.73:25565; jika berhasil, konsol Proxy TRPL langsung mencatat [server connection] Evknzz -> survival has connected.

Uji Lewat Port Alternatif 8443 Jika Firewall Kampus Memfilter Port Game 25565
Apabila langkah 1 masih terputus 30 detik setelah has connected, router kampus mengizinkan jabat tangan TCP awal pada port 25565 tetapi menjatuhkan paket lanjutan protokol game. Belokkan trafik port 8443 (port HTTPS standar yang tidak diblokir firewall kampus) menuju Proxy TRPL (25565) tanpa mengubah konfigurasi Pterodactyl:

Bash
sudo ufw allow 8443/tcp
sudo iptables -t nat -C PREROUTING -i wlp3s0 -p tcp --dport 8443 -j REDIRECT --to-ports 25565 2>/dev/null || \
  sudo iptables -t nat -A PREROUTING -i wlp3s0 -p tcp --dport 8443 -j REDIRECT --to-ports 25565
Verifikasi: Masukkan 10.80.0.73:8443 pada klien Minecraft Java di laptop utama; karakter langsung masuk ke dunia TRPL Survival tanpa jeda 30 detik.

Gunakan Hotspot HP atau Kabel LAN Langsung Jika Sesi Antar-VLAN Kampus Diblokir Total
Jika kedua port di atas tetap mengalami timeout setelah paket awal, pengontrol nirkabel kampus memblokir sesi lanjutan antar-perangkat mahasiswa yang berbeda subnet (10.80.0.73 dan 10.80.2.96). Sambungkan laptop server dan laptop utama ke Hotspot HP yang sama (tidak memakan kuota internet untuk trafik lokal) atau hubungkan dengan kabel LAN langsung (192.168.50.1), lalu tunggu 5 detik agar homelab-sync-ip.sh menyinkronkan IP baru secara otomatis.
Verifikasi: Sambungkan klien Minecraft ke evknz.local:25565 (atau 192.168.50.1:25565 jika memakai kabel LAN) dan pastikan karakter langsung masuk ke dunia TRPL Survival.

n ;.ll;./ ;-/ /

Sepertinya tombol keyboard-mu tertekan tidak sengaja. Santai saja—kalau sudah sempat menguji penyesuaian MTU, port 8443, atau jalur hotspot/LAN tadi, beri tahu saja bagaimana hasilnya agar kita bisa lanjutkan.

Ikon hati merah dengan pesan Error connecting to node! Check browser console for details. pada Main Node terjadi karena panel web Pterodactyl sudah berhasil dimuat dari IP kampus (10.80.0.73:8080), tetapi browser di laptop utamamu masih mencoba menghubungi daemon Wings menggunakan FQDN IP kost lama (192.168.1.105) atau ditolak oleh pengaturan CORS (allowed_origins) Wings.   
image_8b4bab.png

Hapus Pengalihan Port 8443 (Jika Sempat Dipasang) & Periksa Port Wings
Jika kamu sempat menjalankan aturan pengalihan port 8443 ke 25565 sebelumnya, hapus aturan tersebut agar tidak membajak port komunikasi daemon Wings, lalu periksa port aktif Wings:

Bash
sudo iptables -t nat -D PREROUTING -i wlp3s0 -p tcp --dport 8443 -j REDIRECT --to-ports 25565 2>/dev/null || true
sudo grep -E 'port:|remote:' /etc/pterodactyl/config.yml
Verifikasi: Terminal menampilkan nomor port daemon Wings (misalnya port: 8082 atau port: 8443) dan URL remote:.

Sinkronkan Otomatis FQDN Main Node, CORS Wings, & Firewall ke IP Kampus (10.80.0.73)
Jalankan blok perintah berikut di terminal Ubuntu Server untuk memperbarui alamat FQDN Main Node di database Pterodactyl, menambahkan [http://10.80.0.73:8080](http://10.80.0.73:8080) ke allowed_origins Wings, membuka port Wings di UFW, serta menyimpannya ke dalam skrip otomatis /usr/local/bin/homelab-sync-ip.sh:

Bash
sudo tee /usr/local/bin/sync-ptero-node.sh > /dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

NEW_IP=$(ip -4 route get 1.1.1.1 2>/dev/null | awk '{for(i=1;i<=NF;i++) if($i=="src") print $(i+1)}' | head -n1)
[[ -z "${NEW_IP:-}" ]] && exit 0

# 1. Perbarui kolom fqdn pada Main Node di database Pterodactyl
PANEL_CID=$(docker ps --filter "publish=8080" --format "{{.ID}}" | head -n1)
if [[ -n "$PANEL_CID" ]]; then
  docker exec -e NEW_IP="$NEW_IP" "$PANEL_CID" php -r '
    $pdo = new PDO(
      "mysql:host=" . getenv("DB_HOST") . ";port=" . (getenv("DB_PORT") ?: 3306) . ";dbname=" . getenv("DB_DATABASE"),
      getenv("DB_USERNAME"),
      getenv("DB_PASSWORD")
    );
    $stmt = $pdo->prepare("UPDATE nodes SET fqdn = ?");
    $stmt->execute([getenv("NEW_IP")]);
    echo "FQDN Main Node diperbarui ke: " . getenv("NEW_IP") . PHP_EOL;
  '
fi

# 2. Perbarui allowed_origins di /etc/pterodactyl/config.yml & buka port Wings di UFW
if [[ -f /etc/pterodactyl/config.yml ]]; then
  WINGS_PORT=$(python3 - <<PY
import re
with open("/etc/pterodactyl/config.yml", "r", encoding="utf-8") as f:
    txt = f.read()

m = re.search(r'(?m)^\s*port:\s*(\d+)', txt)
port = m.group(1) if m else "8443"

origins_block = (
    "allowed_origins:\n"
    f"- http://${NEW_IP}:8080\n"
    "- http://evknz.local:8080\n"
    "- http://127.0.0.1:8080\n"
)
if re.search(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', txt):
    txt = re.sub(r'(?ms)^allowed_origins:\n(?:\s*-.*\n)*', origins_block, txt, count=1)
else:
    txt += "\n" + origins_block

with open("/etc/pterodactyl/config.yml", "w", encoding="utf-8") as f:
    f.write(txt)
print(port)
PY
)
  ufw allow "${WINGS_PORT}/tcp" >/dev/null 2>&1 || true
  systemctl restart wings
  echo "Wings dimuat ulang pada port ${WINGS_PORT} dengan origin http://${NEW_IP}:8080"
fi
EOF

sudo chmod +x /usr/local/bin/sync-ptero-node.sh
sudo /usr/local/bin/sync-ptero-node.sh

# Tambahkan pemanggilan otomatis ke homelab-sync-ip.sh saat Wi-Fi berpindah
sudo grep -q 'sync-ptero-node.sh' /usr/local/bin/homelab-sync-ip.sh || \
  sudo sed -i '/Sinkronisasi selesai/i /usr/local/bin/sync-ptero-node.sh || true' /usr/local/bin/homelab-sync-ip.sh
Verifikasi: Terminal mencetak FQDN Main Node diperbarui ke: 10.80.0.73 dan Wings dimuat ulang pada port ... dengan origin [http://10.80.0.73:8080](http://10.80.0.73:8080).

Muat Ulang Halaman Pterodactyl Panel di Browser
Kembali ke tab browser [http://10.80.0.73:8080/admin/nodes](http://10.80.0.73:8080/admin/nodes) di laptop utama lalu tekan Ctrl + Shift + R (hard refresh).
Verifikasi: Ikon hati di sebelah Main Node berubah menjadi hijau, dan menu Servers → Console pada Proxy TRPL serta TRPL Survival kembali terhubung normal.   
image_8b4bab.png

oke sudah kembali menyala, namun server saya masih tidak dapat diakses. bagaimana cara penyelesaiannya?

Halaman Pterodactyl Panel (10.80.0.73:8080) dan koneksi daemon Main Node sudah berhasil terbuka dari laptop utamamu (10.80.2.96), yang membuktikan Wi-Fi kampus mengizinkan lalu lintas web antar-laptop tetapi memblokir atau menahan paket lanjutan pada port game 25565 setelah jabat tangan awal.

Nonaktifkan Kompresi Paket Lokal & Pantau Paket Balasan (tcpdump)
Matikan kompresi paket pada velocity.toml (tidak diperlukan di jaringan lokal dan mencegah hambatan paket pada OpenJDK 25), lalu tangkap 12 paket saat kamu menekan Join Server di Minecraft:

Bash
PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
sudo sed -i 's/^compression-threshold = .*/compression-threshold = -1/' "$PROXY_VOL/velocity.toml"
sudo chown pterodactyl:pterodactyl "$PROXY_VOL/velocity.toml"
sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e
sleep 3
sudo tcpdump -i wlp3s0 port 25565 -n -c 12
Perhatikan arah paket di terminal: jika baris 10.80.0.73.25565 > 10.80.2.96 mengulang nomor seq yang sama berkali-kali tanpa balasan ack dari laptop utamamu, firewall kampus terbukti memblokir port standar game 25565.
Verifikasi: Terminal menampilkan pertukaran paket dua arah tanpa pengulangan seq, dan Minecraft langsung masuk ke dunia TRPL Survival.

Lewati Pemblokiran Port Game Kampus Menggunakan Port Web (8085)
Karena port berbasis web (8080) terbukti lolos di Wi-Fi kampus, belokkan port alternatif 8085 menuju Proxy TRPL (25565) agar lalu lintas Minecraft melewati filter port game router kampus:

Bash
sudo ufw allow 8085/tcp
sudo iptables -t nat -C PREROUTING -i wlp3s0 -p tcp --dport 8085 -j REDIRECT --to-ports 25565 2>/dev/null || \
  sudo iptables -t nat -A PREROUTING -i wlp3s0 -p tcp --dport 8085 -j REDIRECT --to-ports 25565
Buka menu Multiplayer Minecraft Java di laptop utama, lalu sambungkan ke 10.80.0.73:8085 (atau evknz.local:8085).
Verifikasi: Ikon sinyal server di Minecraft menyala hijau dan karakter berhasil masuk ke dunia TRPL Survival.

Gunakan Hotspot HP atau Kabel LAN Jika Firewall Kampus Memakai Inspeksi Paket (DPI)
Apabila akses melalui port 8085 tetap terputus setelah 30 detik, firewall kampus menerapkan Deep Packet Inspection (DPI) yang menolak protokol Minecraft di semua port. Sambungkan laptop server dan laptop utama ke Hotspot HP yang sama (trafik lokal antar-perangkat tidak memotong kuota internet) atau hubungkan dengan kabel LAN langsung (192.168.50.1), lalu tunggu 5 detik agar homelab-sync-ip.sh menyinkronkan IP baru secara otomatis.
Verifikasi: Sambungkan Minecraft ke evknz.local:25565 (atau 192.168.50.1:25565 untuk kabel LAN) dan pastikan konsol Proxy TRPL mencatat [server connection] Evknzz -> survival has connected.

evankece325@evknz:~$ PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"

sudo sed -i 's/^compression-threshold = .*/compression-threshold = -1/' "$PROXY_VOL/velocity.toml"

sudo chown pterodactyl:pterodactyl "$PROXY_VOL/velocity.toml"

sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e

sleep 3

sudo tcpdump -i wlp3s0 port 25565 -n -c 12

f32b74ed-cbe2-49fc-8e19-d5f192bb846e

tcpdump: verbose output suppressed, use -v[v]... for full protocol decode

listening on wlp3s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes

Perintah tcpdump pada terminalmu masih dalam posisi menunggu karena belum ada klik Refresh atau Join Server dari Minecraft saat perekaman paket dimulai.

Berdasarkan log Velocity sebelumnya (Evknzz has connected lalu otomatis disconnected tepat setelah 30 detik tanpa baris -> survival), klienmu sebenarnya sudah berhasil menembus Wi-Fi kampus dan masuk ke Proxy TRPL, tetapi Proxy TRPL (172.18.0.x) terblokir firewall UFW saat mencoba meneruskan pemain ke TRPL Survival (172.17.0.1:25555).

Hentikan tcpdump & Buka Akses Firewall Internal Docker ke Port 25555
Tekan Ctrl + C di terminal Ubuntu Server untuk menghentikan tcpdump, lalu jalankan perintah berikut untuk menempatkan izin trafik internal Docker (172.16.0.0/12) pada urutan teratas UFW:

Bash
sudo ufw insert 1 allow from 172.16.0.0/12 to any port 25555 proto tcp
sudo ufw reload
Verifikasi: Jalankan sudo ufw status numbered dan pastikan baris ALLOW IN dari 172.16.0.0/12 ke port 25555/tcp berada di nomor [ 1 ].

Uji Jalur Koneksi dari Dalam Container Proxy TRPL ke TRPL Survival
Pastikan container Proxy TRPL benar-benar bisa menjangkau 172.17.0.1:25555 tanpa terhalang firewall:

Bash
sudo docker exec f32b74ed-cbe2-49fc-8e19-d5f192bb846e bash -c 'timeout 3 bash -c "</dev/tcp/172.17.0.1/25555" && echo "TERHUBUNG KE SURVIVAL" || echo "GAGAL TERHUBUNG"'
Verifikasi: Terminal mencetak pesan TERHUBUNG KE SURVIVAL.

Sambungkan Minecraft & Periksa Log Koneksi
Buka Minecraft Java di laptop utama dan masuk ke 10.80.0.73:25565, lalu periksa log terbaru Proxy TRPL di terminal server:

Bash
sudo docker logs --tail 15 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Log menampilkan baris [server connection] Evknzz -> survival has connected dan karakter langsung muncul di dunia TRPL Survival.

evankece325@evknz:~$ PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"

sudo sed -i 's/^compression-threshold = .*/compression-threshold = -1/' "$PROXY_VOL/velocity.toml"

sudo chown pterodactyl:pterodactyl "$PROXY_VOL/velocity.toml"

sudo docker restart f32b74ed-cbe2-49fc-8e19-d5f192bb846e

sleep 3

sudo tcpdump -i wlp3s0 port 25565 -n -c 12

f32b74ed-cbe2-49fc-8e19-d5f192bb846e

tcpdump: verbose output suppressed, use -v[v]... for full protocol decode

listening on wlp3s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes

05:07:21.515023 IP 10.80.2.96.61933 > 10.80.0.73.25565: Flags [S], seq 1706347948, win 65535, options [mss 1460,nop,wscale 8,nop,nop,sackOK], length 0

05:07:21.515132 IP 10.80.0.73.25565 > 10.80.2.96.61933: Flags [S.], seq 3199488356, ack 1706347949, win 64240, options [mss 1300,nop,nop,sackOK,nop,wscale 10], length 0

05:07:21.603419 IP 10.80.2.96.61933 > 10.80.0.73.25565: Flags [.], ack 1, win 255, length 0

05:07:21.603419 IP 10.80.2.96.61933 > 10.80.0.73.25565: Flags [P.], seq 1:20, ack 1, win 255, length 19

05:07:21.603419 IP 10.80.2.96.61933 > 10.80.0.73.25565: Flags [P.], seq 20:45, ack 1, win 255, length 25

05:07:21.603513 IP 10.80.0.73.25565 > 10.80.2.96.61933: Flags [.], ack 20, win 63, length 0

05:07:21.603524 IP 10.80.0.73.25565 > 10.80.2.96.61933: Flags [.], ack 45, win 63, length 0

05:07:21.623987 IP 10.80.0.73.25565 > 10.80.2.96.61933: Flags [P.], seq 1:5, ack 45, win 63, length 4

05:07:21.626759 IP 10.80.0.73.25565 > 10.80.2.96.61933: Flags [P.], seq 5:48, ack 45, win 63, length 43

05:07:21.807164 IP 10.80.0.73.25565 > 10.80.2.96.61933: Flags [P.], seq 5:48, ack 45, win 63, length 43

05:07:22.059511 IP 10.80.2.96.61933 > 10.80.0.73.25565: Flags [.], ack 48, win 255, length 0

05:07:22.059511 IP 10.80.2.96.61933 > 10.80.0.73.25565: Flags [.], ack 48, win 255, options [nop,nop,sack 1 {5:48}], length 0

12 packets captured

16 packets received by filter

0 packets dropped by kernel

Hasil tcpdump tersebut memastikan jalur Wi-Fi kampus antara laptop utama (10.80.2.96) dan Proxy TRPL (10.80.0.73:25565) sudah berhasil sepenuhnya—paket Login Success (seq 5:48) terkirim dan sudah dibalas ack 48 oleh klien Minecraft. Koneksi terhenti 30 detik setelahnya karena aturan DENY 25555/tcp di UFW berada di urutan atas dan memblokir Proxy TRPL saat mencoba meneruskan pemain ke server backend TRPL Survival (172.17.0.1:25555).

Perbaiki Urutan Aturan Firewall UFW untuk Jalur Internal Docker (25555 & 25575)
Hapus aturan DENY yang menghalangi lalu lintas internal dan tempatkan izin subnet Docker (172.16.0.0/12) pada urutan teratas UFW:

Bash
sudo ufw delete deny 25555/tcp 2>/dev/null || true
sudo ufw delete deny 25575/tcp 2>/dev/null || true
sudo ufw insert 1 allow from 172.16.0.0/12 to any port 25555 proto tcp
sudo ufw insert 2 allow from 172.16.0.0/12 to any port 25575 proto tcp
sudo ufw reload
Verifikasi: Jalankan sudo ufw status numbered dan pastikan aturan ALLOW IN dari 172.16.0.0/12 ke port 25555/tcp dan 25575/tcp tercatat di urutan [ 1 ] dan [ 2 ].

Uji Jalur Koneksi dari Dalam Container Proxy TRPL ke TRPL Survival
Pastikan Proxy TRPL kini bisa membuka koneksi TCP ke port 25555 milik TRPL Survival secara instan:

Bash
sudo docker exec f32b74ed-cbe2-49fc-8e19-d5f192bb846e bash -c 'timeout 3 bash -c "</dev/tcp/172.17.0.1/25555" && echo "TERHUBUNG KE SURVIVAL" || echo "GAGAL TERHUBUNG"'
Verifikasi: Terminal langsung menampilkan pesan TERHUBUNG KE SURVIVAL tanpa jeda 3 detik.

Sambungkan Kembali Klien Minecraft ke Server
Buka menu Multiplayer Minecraft Java di laptop utama, masuk ke 10.80.0.73:25565 (atau evknz.local:25565), lalu periksa log Proxy TRPL:

Bash
sudo docker logs --tail 15 f32b74ed-cbe2-49fc-8e19-d5f192bb846e
Verifikasi: Log menampilkan baris [server connection] Evknzz -> survival has connected dan karakter langsung muncul di dalam dunia TRPL Survival.

saya ingin seluruh percakapan kita dari awal sampai saat ini pada sesi ini dipindah kedalam file .md yang nantinya akan saya kirimkan ke sesi sebelah. jadi file tersebut ketika saya kirimkan ke ai lainnya, mereka dapat mengerti dan melanjutkan isi percakapan

Saya akan menyusun seluruh riwayat konfigurasi teknis, arsitektur jaringan, skrip otomatisasi yang telah terpasang, serta langkah pemecahan masalah terakhir ke dalam file Markdown agar dapat langsung dipahami dan dilanjutkan pada sesi AI berikutnya.

Dokumentasi & Handoff Lengkap Homelab
12 Des, 10.42
File homelab_handoff_context.md sudah siap. Kamu bisa menyalin atau mengunduh isinya dan langsung memberikannya ke sesi berikutnya agar pembahasannya tersambung dari titik perbaikan UFW internal dan pengaturan publikasi server.

ini hanya yang baru-baru ini saja, aku ingin dari awal banget, bener bener pertama kali percakapan kita dimulai

Saya akan memperbarui dokumen homelab_handoff_context.md agar mencakup kronologi pembangunan homelab dari tahap paling awal—mulai dari inisialisasi Ubuntu Server, Pterodactyl & Wings, jaringan Proxy TRPL & TRPL Survival, modul web (Nginx Proxy Manager, Nextcloud, Realtime Status Monitor via RCON), hingga sistem otomatisasi jaringan, evaluasi opsi publikasi, dan status pemecahan masalah terakhir.

Dokumentasi & Handoff Lengkap Homelab
12 Des, 10.42
oke untuk masalah server minecraftku telah teratasi semuanya

Seluruh jalur jaringan dari Proxy TRPL ke TRPL Survival, sinkronisasi IP otomatis saat berpindah Wi-Fi, hingga koneksi daemon Main Node kini sudah berjalan normal.

Jika nanti ingin melanjutkan ke tahap akses publik, fokus berikutnya tinggal dua hal:

Keamanan Akun: Pasang AuthMeVelocity dan AuthMeReloaded sebelum server dibuka ke luar jaringan agar akun admin (Evknzz) terlindungi kata sandi.

Jalur Publik: Jalankan tunnel pilihanmu (seperti Portwarp atau NetBird Reverse Proxy) untuk port game 25565/19132, serta Cloudflare Tunnel untuk layanan web (80, 8080, 8081, 8090).

Beri tahu saja kalau ingin langsung mengeksekusi salah satunya atau memperbarui catatan homelab_handoff_context.md dengan status terbaru ini.

bagaimana caranya agar kamu melihat isi dalam konfigurasiku selama ini? apakah ada cara

Secara default saya tidak memiliki akses SSH langsung ke terminal Ubuntu Server milikmu (evknz), tetapi ada tiga cara praktis agar saya dapat membaca dan menganalisis seluruh isi konfigurasi homelab milikmu kapan saja.

Cara 1 — Skrip Snapshot Otomatis + Unggah File ke Chat (Paling Cepat & Aman)
Kamu bisa membuat satu perintah di Ubuntu Server yang mengumpulkan seluruh konfigurasi penting (status jaringan, firewall UFW, container Docker, config.yml Wings, velocity.toml, server.properties, docker-compose.yml, serta skrip otomatisasi IP) ke dalam satu file teks sambil menyensor otomatis baris kata sandi, token, dan secret sebelum file tersebut diunggah ke chat ini.

Buat Skrip Pembuat Snapshot /usr/local/bin/export-homelab-config.sh
Jalankan blok perintah berikut di terminal Ubuntu Server:

Bash
sudo tee /usr/local/bin/export-homelab-config.sh > /dev/null <<'EOF'
#!/usr/bin/env bash

OUT_FILE="/home/evankece325/homelab-config-snapshot.txt"

redact() {
  sed -E 's/(password|secret|token|key|APP_KEY|DB_PASSWORD|REDIS_PASSWORD|rcon\.password)([[:space:]]*[:=][[:space:]]*).*/\1\2[REDACTED]/Ig'
}

{
  echo "=== HOMELAB CONFIG SNAPSHOT ($(date '+%Y-%m-%d %H:%M:%S')) ==="
  echo ""
  echo "--- 1. NETWORK & FIREWALL ---"
  ip -4 -brief addr
  echo ""
  ufw status numbered 2>/dev/null || true

  echo ""
  echo "--- 2. DOCKER CONTAINERS ---"
  docker ps -a --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"

  echo ""
  echo "--- 3. PTERODACTYL WINGS (/etc/pterodactyl/config.yml) ---"
  [[ -f /etc/pterodactyl/config.yml ]] && cat /etc/pterodactyl/config.yml | redact

  echo ""
  echo "--- 4. VELOCITY PROXY (velocity.toml) ---"
  PROXY_VOL="/var/lib/pterodactyl/volumes/f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
  [[ -f "$PROXY_VOL/velocity.toml" ]] && cat "$PROXY_VOL/velocity.toml" | redact

  echo ""
  echo "--- 5. PAPERMC SURVIVAL (server.properties) ---"
  PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
  [[ -f "$PAPER_VOL/server.properties" ]] && cat "$PAPER_VOL/server.properties" | redact

  echo ""
  echo "--- 6. CUSTOM AUTOMATION SCRIPTS ---"
  for script in /usr/local/bin/homelab-sync-ip.sh /usr/local/bin/sync-ptero-node.sh /etc/networkd-dispatcher/routable.d/50-homelab-sync; do
    if [[ -f "$script" ]]; then
      echo ">>> FILE: $script <<<"
      cat "$script" | redact
      echo ""
    fi
  done

  echo "--- 7. DOCKER COMPOSE FILES ---"
  find /home/evankece325 /opt /srv -maxdepth 3 -name "docker-compose*.yml" 2>/dev/null | while read -r f; do
    echo ">>> FILE: $f <<<"
    cat "$f" | redact
    echo ""
  done
} > "$OUT_FILE"

chown evankece325:evankece325 "$OUT_FILE"
echo "Snapshot berhasil dibuat di: $OUT_FILE"
EOF

sudo chmod +x /usr/local/bin/export-homelab-config.sh
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Jalankan ls -lh ~/homelab-config-snapshot.txt dan pastikan file berukuran beberapa kilobita muncul di direktori home.

Pindahkan File ke Laptop Utama & Unggah ke Chat
Buka Windows PowerShell di laptop utama lalu salin file snapshot tersebut dari server (ganti evknz.local dengan IP aktif server jika perlu):

PowerShell
scp evankece325@evknz.local:~/homelab-config-snapshot.txt "$HOME\Downloads\"
Setelah terunduh ke folder Downloads, klik tombol + (Tambahkan file) di kolom chat Gemini dan unggah homelab-config-snapshot.txt. Setiap kali kamu mengubah konfigurasi di masa mendatang, cukup jalankan ulang sudo /usr/local/bin/export-homelab-config.sh untuk memperbarui file tersebut.
Verifikasi: File homelab-config-snapshot.txt tampil sebagai lampiran di kolom chat dan isinya dapat langsung saya baca seluruhnya.

Cara 2 — Sinkronisasi Otomatis ke Google Drive (rclone)
Jika ingin file homelab-config-snapshot.txt otomatis terunggah ke Google Drive setiap kali konfigurasi atau jaringan berubah sehingga kamu bisa melampirkannya langsung dari menu Google Drive di chat Gemini tanpa memakai perintah scp:

Pasang & Tautkan rclone di Ubuntu Server

Bash
sudo apt-get update && sudo apt-get install -y rclone
rclone config
Pilih n (New remote), beri nama gdrive, pilih tipe Google Drive, lalu ikuti tautan autentikasi di browser untuk menghubungkan akun Google milikmu.
Verifikasi: Jalankan rclone listremotes dan pastikan muncul gdrive:.

Tambahkan Perintah Unggah Otomatis ke Skrip Snapshot
Tambahkan baris berikut ke bagian paling bawah /usr/local/bin/export-homelab-config.sh agar snapshot langsung dikirim ke folder Homelab-Backup di Google Drive:

Bash
echo 'sudo -u evankece325 rclone copy "$OUT_FILE" gdrive:Homelab-Backup/' | sudo tee -a /usr/local/bin/export-homelab-config.sh
sudo /usr/local/bin/export-homelab-config.sh
Verifikasi: Buka Google Drive di browser dan pastikan file homelab-config-snapshot.txt muncul di dalam folder Homelab-Backup.

Cara 3 — Simpan di Repositori GitHub Privat (Untuk Riwayat Perubahan)
Jika kamu juga ingin menyimpan riwayat versi setiap perubahan konfigurasi (version control):

Buat repositori privat baru di GitHub (misalnya trpl-homelab-configs), lalu salin file snapshot dari Cara 1 atau folder konfigurasi terpisah ke dalam folder Git lokal dan dorong (push) ke GitHub.

Saat memulai sesi baru atau meminta audit konfigurasi, kamu tinggal mengunggah file dari repositori tersebut atau menempelkan tautan/isinya ke chat.

Pada layar terminal SSH evankece325@evknz, perintah instalasi (sudo apt-get update && sudo apt-get install -y rclone) tidak sengaja tertempel ke dalam isian client_id>, sehingga client_id terisi teks yang salah dan proses konfigurasi kini berhenti menunggu di baris client_secret>. Jika dilanjutkan dalam kondisi ini, autentikasi ke Google Drive akan ditolak.   
image_ded95a.png

Batalkan Konfigurasi Saat Ini & Ulangi dengan client_id Kosong
Tekan Ctrl + C di jendela terminal tersebut untuk membatalkan pengaturan yang keliru, lalu jalankan ulang perintah konfigurasi:

Bash
rclone config
Isi setiap pertanyaan secara berurutan seperti berikut:

n/s/q> → ketik n lalu Enter

name> → ketik gdrive lalu Enter

Storage> → ketik 18 lalu Enter

client_id> → biarkan kosong, langsung tekan Enter

client_secret> → biarkan kosong, langsung tekan Enter

scope> → ketik 1 lalu Enter

service_account_file> → biarkan kosong, langsung tekan Enter

Edit advanced config? (y/n) → ketik n lalu Enter

Verifikasi: Terminal berhenti pada pertanyaan Use auto config? (y/n) tanpa ada teks perintah yang nyasar di kolom isian.

Hubungkan Autentikasi Google Drive ke Browser Laptop Windows
Karena Ubuntu Server berjalan tanpa tampilan layar grafis (headless), buka tab PowerShell baru di Windows Terminal (klik tanda + di sebelah tab evankece325@evknz) lalu jalankan penerusan port lokal sementara:

PowerShell
ssh -L 53682:127.0.0.1:53682 evankece325@evknz.local
Biarkan tab baru tersebut tetap terbuka, kembali ke tab terminal pertama yang menanyakan Use auto config?, ketik y lalu Enter, kemudian salin URL [http://127.0.0.1:53682/auth?state=](http://127.0.0.1:53682/auth?state=)... yang muncul di terminal dan buka di browser Chrome laptop Windows untuk login ke akun Google milikmu.

Verifikasi: Halaman browser menampilkan pesan Success! All done. Please go back to rclone. dan terminal Ubuntu berpindah ke pertanyaan berikutnya.

Simpan Remote gdrive & Uji Unggah File Snapshot
Selesaikan tiga pertanyaan terakhir di terminal Ubuntu:

Configure this as a Shared Drive (Team Drive)? → ketik n lalu Enter

Keep this "gdrive" remote? → ketik y lalu Enter

e/n/d/r/c/s/q> → ketik q lalu Enter

Setelah kembali ke prompt shell normal, jalankan skrip snapshot dan cek apakah file sudah masuk ke Google Drive:

Bash
grep -q 'rclone copy' /usr/local/bin/export-homelab-config.sh || \
  echo 'sudo -u evankece325 rclone copy "$OUT_FILE" gdrive:Homelab-Backup/' | sudo tee -a /usr/local/bin/export-homelab-config.sh
sudo /usr/local/bin/export-homelab-config.sh
rclone ls gdrive:Homelab-Backup/
Verifikasi: Terminal mencetak nama file homelab-config-snapshot.txt di folder Homelab-Backup dan file tersebut langsung muncul di tab Google Drive browsermu.


image_ded95a.png
Proses rclone di server sudah siap dan sedang menunggu konfirmasi login Google melalui port lokal 53682. Karena Ubuntu Server tidak memiliki antarmuka grafis, lanjutkan dengan tiga langkah berikut dari laptop Windows:   
image_dee0dd.png

Buka Terowongan Port 53682 di Tab Baru Windows Terminal
Biarkan tab terminal yang menampilkan Waiting for code... tetap terbuka, lalu klik ikon + di bagian atas Windows Terminal untuk membuka tab PowerShell baru dan jalankan perintah berikut (ganti evknz.local dengan IP aktif server jika diperlukan):

PowerShell
ssh -L 53682:127.0.0.1:53682 evankece325@evknz.local
Verifikasi: Tab baru berhasil masuk ke prompt evankece325@evknz tanpa pesan galat port terpakai.

Buka Tautan Otorisasi di Browser Laptop Windows
Salin tautan lengkap yang muncul pada terminal pertama dan buka di browser Chrome laptop Windows, lalu masuk ke akun Google dan klik Allow / Izinkan:   
image_dee0dd.png

Plaintext
http://127.0.0.1:53682/auth?state=i7o--NtcAy1fmFJP0tbHSA
Verifikasi: Halaman browser menampilkan pesan Success! All done. Please go back to rclone. dan tab terminal pertama otomatis berpindah dari status Waiting for code... ke pertanyaan berikutnya.

Simpan Konfigurasi gdrive & Unggah File Snapshot
Kembali ke tab terminal pertama lalu selesaikan tiga pertanyaan penutup:

Configure this as a Shared Drive (Team Drive)? → ketik n lalu Enter

Keep this "gdrive" remote? → ketik y lalu Enter

e/n/d/r/c/s/q> → ketik q lalu Enter

Setelah kembali ke prompt shell normal, tambahkan perintah unggah otomatis ke skrip snapshot lalu jalankan untuk menguji pengiriman file:

Bash
grep -q 'rclone copy' /usr/local/bin/export-homelab-config.sh || \
  echo 'sudo -u evankece325 rclone copy "$OUT_FILE" gdrive:Homelab-Backup/' | sudo tee -a /usr/local/bin/export-homelab-config.sh
sudo /usr/local/bin/export-homelab-config.sh
rclone ls gdrive:Homelab-Backup/
Verifikasi: Terminal mencetak nama berkas homelab-config-snapshot.txt dan berkas tersebut muncul di dalam folder Homelab-Backup pada tab Google Drive di browsermu.

2026/12/09 14:13:41 NOTICE: Waiting for code...

2026/12/09 14:16:13 NOTICE: Got code

Configure this as a Shared Drive (Team Drive)?



y) Yes

n) No (default)

y/n>

Autentikasi Google Drive sudah berhasil diterima (Got code); selesaikan tiga konfirmasi penutup di terminal lalu unggah berkas snapshot konfigurasi ke Google Drive.

Selesaikan Tiga Konfirmasi Penutup di rclone config

Pada baris y/n> saat ini (Configure this as a Shared Drive (Team Drive)?), ketik n lalu tekan Enter.

Pada pertanyaan Keep this "gdrive" remote?, ketik y lalu tekan Enter.

Pada menu utama e/n/d/r/c/s/q>, ketik q lalu tekan Enter untuk keluar dari pengaturan rclone.

Verifikasi: Terminal kembali ke prompt shell normal evankece325@evknz:~$.

Tautkan Pengunggahan Otomatis ke Skrip Snapshot & Jalankan
Jalankan perintah berikut untuk menambahkan pengiriman otomatis ke Google Drive pada /usr/local/bin/export-homelab-config.sh sekaligus membuat dan mengunggah berkas snapshot pertama:

Bash
grep -q 'rclone copy' /usr/local/bin/export-homelab-config.sh || \
  echo 'sudo -u evankece325 rclone copy "$OUT_FILE" gdrive:Homelab-Backup/' | sudo tee -a /usr/local/bin/export-homelab-config.sh
sudo /usr/local/bin/export-homelab-config.sh
rclone ls gdrive:Homelab-Backup/
Verifikasi: Terminal menampilkan ukuran berkas diikuti nama homelab-config-snapshot.txt, dan berkas tersebut muncul di dalam folder Homelab-Backup pada Google Drive di browsermu.

Tutup Tab Terowongan SSH Sementara & Lampirkan File ke Chat

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 22 dari 151
FILE-INI          : part_022_dari_151.md
KATA-GLOBAL       : #84,427 s.d. #88,429 dari 650,101 kata
SHA256-ISI        : ad8f85364010
ID-KELUAR         : [BATAS-022]  --> cocokkan dengan ID-MASUK di awal part_023_dari_151.md
BERLANJUT-KE      : part_023_dari_151.md (dimulai di kata global #88,430)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... pada Google Drive di browsermu. Tutup Tab Terowongan SSH Sementara & Lampirkan File ke Chat"
AWAL-BAGIAN-BARU  : "Tutup tab kedua di Windows Terminal yang tadi menjalankan ssh -L 53682:... karena proses autentikasi ..."
=============================================================== -->
