<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 108 dari 151
FILE-INI          : part_108_dari_151.md
KATA-GLOBAL       : #450,510 s.d. #455,086 dari 650,101 kata (4,577 kata)
SHA256-ISI        : 3478ec583e00
ID-MASUK          : [BATAS-107]  <-- cocokkan dengan ID-KELUAR di akhir part_107_dari_151.md
TERSAMBUNG-DARI   : part_107_dari_151.md (berakhir di kata global #450,509)
AKHIR-BAGIAN-LALU : "... publik agar angka asli hingga ke VM 85.211.177.143 terbaca (bukan berhenti di hop 10): Bash"
AWAL-BAGIAN-INI   : "sudo mtr --tcp -P 25565 -rw -c 20 85.211.177.143 Verifikasi: Hop 11 menampilkan 85.211.177.143 dengan ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
sudo mtr --tcp -P 25565 -rw -c 20 85.211.177.143
Verifikasi: Hop 11 menampilkan 85.211.177.143 dengan Loss% 0.0% dan Avg di kisaran 33–36 ms.

Tarik info layanan & konfigurasi frp sekaligus (sisa Tahap 1 + persiapan Tahap 4)
Jalankan ini di evknz untuk memastikan frpc benar-benar menembak IP publik 85.211.177.143 (bukan IP Tailscale 100.x.x.x) dan melihat port frp aktif:

Bash
systemctl list-units --type=service '*frp*'
ps aux | grep frpc
grep -v -i 'token' /path/ke/frpc.toml
(Ganti /path/ke/frpc.toml dengan lokasi file yang muncul di output ps aux — grep -v -i 'token' dipakai agar token autentikasi kamu tidak ikut tercetak.)
Verifikasi: serverAddr tertulis "85.211.177.143", transport.useCompression tidak diset true, dan nama service serta serverPort terlihat jelas.

Lanjut eksekusi Tahap 2 (BBR + fq + tcp_fastopen=3) dan Tahap 3 (velocity.toml)
Jalankan skrip /etc/sysctl.d/99-mc-network.conf di evknz dan VM Azure lalu restart layanan frps/frpc seperti langkah pada pesan sebelumnya, kemudian set compression-level = 1 dan tcp-fast-open = true di velocity.toml (pastikan network-compression-threshold=-1 tetap ada di server.properties Paper).
Verifikasi: Setelah restart, sysctl net.ipv4.tcp_congestion_control mengembalikan bbr dan perintah ss -tin state established '( dport = :<serverPort> or sport = :<serverPort> )' menampilkan algoritma bbr pada soket aktif frp.

Lakukan uji A/B Tahap 4 setelah BBR dan Velocity selesai
Setelah baseline baru tercatat, baru uji transport.tcpMux = false (dengan maxPoolCount di frps.toml dan poolCount di frpc.toml) atau alihkan ke quic.
Verifikasi: Bandingkan ping rata-rata dan lonjakan detik pertama pemain masuk selama 5 menit; simpan hanya pengaturan yang benar-benar mempersempit selisih ping pemain dari lantai fisiknya (~65–72 ms).

Kirimkan hasil dari langkah 1, langkah 2 (frpc.toml tanpa token + isi frps.toml tanpa token), serta output verifikasi ss -tin setelah Tahap 2 aktif—langsung kita rapikan perubahan exact untuk Tahap 4 sesuai port dan versi frp yang terpasang.

evankece325@evknz:~$ sudo mtr --tcp -P 25565 -rw -c 20 85.211.177.143

[sudo: authenticate] Password:

Start: 2026-12-19T18:33:52+0700

HOST: evknz Loss% Snt Last Avg Best Wrst StDev

1.|-- _gateway 0.0% 20 0.7 0.7 0.6 0.9 0.1

2.|-- 10.108.0.1 0.0% 20 4.4 4.4 4.1 5.7 0.3

3.|-- 180.250.252.49 0.0% 20 4.2 4.0 3.7 4.5 0.2

4.|-- 36.94.255.113 5.0% 20 14.7 238.2 14.0 1070. 434.7

5.|-- 36.94.255.114 0.0% 20 14.5 17.2 14.0 54.1 8.9

6.|-- be1201.ewa01.jkt32.ntwk.msn.net 0.0% 20 15.7 17.8 14.5 40.7 7.7

7.|-- be1125.owr01.jkt34.ntwk.msn.net 60.0% 20 33.3 32.9 31.2 33.9 0.8

be1124.owr01.jkt34.ntwk.msn.net

be1122.owr01.jkt35.ntwk.msn.net

8.|-- 51.10.70.252 45.0% 20 33.7 33.5 32.6 34.6 0.5

51.10.70.254

9.|-- be2.owr01.kul20.ntwk.msn.net 65.0% 20 33.2 34.9 33.1 42.2 3.3

10.|-- be1012.rwa01.kul20.ntwk.msn.net 0.0% 20 33.3 33.2 31.1 42.1 2.4

po1010.rwa03.kul20.ntwk.msn.net

po1011.rwa04.kul20.ntwk.msn.net

be1010.rwa01.kul20.ntwk.msn.net

be1013.rwa02.kul20.ntwk.msn.net

po1013.rwa04.kul20.ntwk.msn.net

po1012.rwa03.kul20.ntwk.msn.net

be1011.rwa02.kul20.ntwk.msn.net

11.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

12.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

13.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

14.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

15.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

16.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

17.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

18.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

19.|-- 85.211.177.143 60.0% 20 32.8 32.3 31.4 33.0 0.6

evankece325@evknz:~$

Angka latensi asli ke VM Azure Malaysia West (85.211.177.143) sudah terkonfirmasi sangat bersih: rata-rata 32.3 ms (Best 31.4 ms, Wrst 33.0 ms, StDev 0.6 ms). Namun ada satu temuan baru yang wajib dicek sebelum lanjut ke tuning frp: 60.0% loss di hop 19 (85.211.177.143) (hanya 8 dari 20 paket yang dibalas).

Bedah Hasil mtr --tcp -P 25565
Hop	Loss%	Avg (Wrst)	StDev	Arti Sebenarnya
1–3 (_gateway → 180.250.252.49)	0.0%	0.7–4.4 ms (5.7 ms)	0.1–0.3 ms	LAN enp2s0 dan rute awal ISP bersih
4 (36.94.255.113)	5.0%	238.2 ms (1070 ms)	434.7 ms	False positive — router membatasi balasan TTL-expired; hop 5 (36.94.255.114) tetap 0.0% loss
5–6 (36.94.255.114 → jkt32)	0.0%	17.2–17.8 ms (54.1 ms)	7.7–8.9 ms	Sedikit jitter naik dibanding tes ICMP tadi (15.2 ms, StDev 0.7), tapi masih sehat
7–9 (jkt34/35 → kul20)	45–65%	32.9–34.9 ms (42.2 ms)	0.5–3.3 ms	Normal di backbone Microsoft (pembagian jalur ECMP + rate-limit ICMP)
10 (kul20.ntwk.msn.net)	0.0%	33.2 ms (42.1 ms)	2.4 ms	Bukti tidak ada packet loss dari evknz sampai gerbang Kuala Lumpur
11–18 (???)	100%	—	—	Hop internal jaringan virtual (SDN) Azure yang menyembunyikan balasan TTL
19 (85.211.177.143)	60.0%	32.3 ms (33.0 ms)	0.6 ms	RTT fisik sangat stabil (32.3 ms), tetapi ada drop 12/20 probe TCP ke port 25565
Kenapa Hop 19 60.0% Loss (Padahal Hop 10 0.0%)?
Kecil kemungkinannya ini gangguan link/ISP, karena kalau link bermasalah, hop 10 tidak mungkin 0.0% dan 8 balasan yang masuk di hop 19 tidak mungkin sedatar 31.4–33.0 ms (StDev 0.6 ms). Dua tersangka terkuatnya:

Aturan rate-limit pada firewall VM Azure (paling penting dicek): Jika port 25565/tcp memakai ufw limit (batas default Linux UFW sekitar 6 koneksi baru per 30 detik dari satu IP) atau rule iptables/hashlimit, maka 20 probe berurutan dalam ~20 detik otomatis cuma meloloskan sekitar 6–8 paket (~60–70% loss). Kalau ini aktif di server produksi, beberapa pemain yang join atau refresh daftar server berbarengan dari satu IP/CGNAT (termasuk bot stress test) bisa ikut tertahan.

Keanehan cara kerja mtr --tcp / pembatasan half-open SYN di Azure: mtr --tcp terus mengirim paket SYN mentah tanpa menyelesaikan handshake, yang kadang langsung disaring oleh perlindungan kernel (tcp_syncookies/filter VM) atau salah dicocokkan oleh mtr.

Langkah Pengecekan & Eksekusi Sekarang
Pisahkan apakah 60.0% loss itu asli rate-limit atau sekadar quirk mtr --tcp
Jalankan tes koneksi TCP normal 20 kali (jeda 1 detik) dari evknz ke port 25565:

Bash
ok=0; for i in $(seq 1 20); do
  if timeout 2 bash -c ': > /dev/tcp/85.211.177.143/25565' 2>/dev/null; then
    ok=$((ok+1)); printf "OK "
  else
    printf "FAIL "
  fi
  sleep 1
done; echo ""; echo "Berhasil: $ok/20"
Verifikasi: Jika keluar Berhasil: 20/20, artinya angka 60.0% tadi murni perilaku mtr --tcp dan port 25565 aman. Jika muncul pola OK di awal lalu FAIL beruntun (mis. 6–8 sukses), berarti ada rate-limit aktif di sisi Azure/firewall.

Cek aturan firewall port 25565 dan port frp di VM Azure (85.211.177.143)
Masuk via SSH ke VM Azure, lalu cek apakah ada aturan LIMIT:

Bash
sudo ufw status numbered
sudo iptables -S INPUT | grep -E '25565|LIMIT|limit|recent|REJECT|DROP'
Jika aturan 25565/tcp tertulis LIMIT (bukan ALLOW), ganti dengan ALLOW (misalnya catat nomor urut baris LIMIT-nya lalu jalankan sudo ufw allow 25565/tcp lebih dulu sebelum sudo ufw delete <nomor_baris_LIMIT> agar akses tidak sempat tertutup).
Verifikasi: sudo ufw status numbered menampilkan ALLOW IN untuk 25565/tcp, dan jika tes langkah 1 diulang setelah jeda 30 detik, hasilnya menjadi Berhasil: 20/20.

Tarik info layanan & config frp tanpa membocorkan token
Jalankan di evknz (dan perintah frps.toml di VM Azure bila file-nya di sana):

Bash
systemctl list-units --type=service '*frp*'
ps aux | grep -E 'frpc|frps'
grep -v -i 'token' /path/ke/frpc.toml
(Ganti /path/ke/frpc.toml sesuai lokasi file dari output ps aux.)
Verifikasi: Terkonfirmasi serverAddr = "85.211.177.143" (bukan IP 100.x.x.x Tailscale), transport.useCompression tidak true, serta nomor serverPort dan nama service systemd terlihat jelas.

Pastikan BBR + fq + tcp_fastopen=3 sudah aktif setelah Tahap 2
Jalankan di evknz dan VM Azure (ganti <serverPort> dengan port frp dari langkah 3):

Bash
sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.ipv4.tcp_fastopen
ss -tin state established '( dport = :<serverPort> or sport = :<serverPort> )'
Verifikasi: Output sysctl menampilkan fq, bbr, dan 3, lalu soket aktif frp pada ss -tin diawali bbr.

Tempelkan hasil Berhasil: X/20, output ufw status numbered, isi frpc.toml/frps.toml (tanpa token), serta ss -tin di balasan berikutnya—dari situ kita langsung masuk ke eksekusi Tahap 4 (tcpMux/poolCount atau quic) sesuai port dan versi frp yang terpasang.

saya lupa gimana cara masuk ke ssh vm azurenya

Berdasarkan catatan percakapan kamu sebelumnya, akses SSH ke VM Azure Malaysia West (85.211.177.143) menggunakan username azureuser dan file kunci privat network-relay_key.pem di folder Downloads.

1. Perintah Langsung SSH
Jika dari Windows PowerShell:

PowerShell
ssh -i "$env:USERPROFILE\Downloads\network-relay_key.pem" azureuser@85.211.177.143
Jika dari Linux Mint / Ubuntu / WSL (atur izin file kunci dulu satu kali):

Bash
chmod 400 ~/Downloads/network-relay_key.pem
ssh -i ~/Downloads/network-relay_key.pem azureuser@85.211.177.143
(Kalau file network-relay_key.pem pernah kamu pindahkan ke folder lain, sesuaikan path setelah opsi -i.)

Verifikasi: Jika muncul pertanyaan Are you sure you want to continue connecting?, ketik yes lalu tekan Enter; koneksi berhasil saat prompt terminal berubah menjadi azureuser@<nama-vm>:~$.

2. Jika Gagal Masuk (Kendala Paling Umum)
Muncul error Permissions ... are too open / UNPROTECTED PRIVATE KEY FILE!

Di Windows PowerShell, hapus pewarisan izin lalu beri akses baca hanya untuk akunmu:

PowerShell
icacls "$env:USERPROFILE\Downloads\network-relay_key.pem" /inheritance:r
icacls "$env:USERPROFILE\Downloads\network-relay_key.pem" /grant:r "${env:USERNAME}:R"
Di Linux / WSL, pastikan perintah chmod 400 di atas sudah dijalankan (file di partisi NTFS Windows kadang tidak mengikuti chmod — salin dulu ke ~/.ssh/network-relay_key.pem lalu jalankan chmod 400 ~/.ssh/network-relay_key.pem).

Verifikasi: Jalankan ulang perintah ssh -i ... dan pastikan peringatan unprotected private key tidak muncul lagi.

File network-relay_key.pem tidak ditemukan di Downloads

Cari lokasinya dulu:

PowerShell: Get-ChildItem -Path $env:USERPROFILE -Filter "*network-relay*" -Recurse -ErrorAction SilentlyContinue

Linux: find ~ -name "*network-relay*" 2>/dev/null

Jika file .pem benar-benar hilang (Azure hanya memberikan unduhan awal satu kali saat VM dibuat), buka Azure Portal → pilih VM kamu → menu pemulihan akses (Reset password / reset SSH public key) untuk memasukkan SSH public key baru (~/.ssh/id_ed25519.pub atau id_rsa.pub) ke akun azureuser.

Verifikasi: Setelah lokasi file ditemukan atau kunci baru didaftarkan, sambungkan ulang dengan ssh -i <path-kunci-baru> azureuser@85.211.177.143 dan pastikan prompt login berhasil masuk.

Koneksi timeout atau Connection refused

Pastikan di Azure Portal → VM → bagian Networking, aturan inbound untuk port 22/tcp (SSH) masih terbuka dan mengizinkan IP publik kamu (terutama jika sebelumnya pernah dipersempit).

Pastikan juga kamu tidak sedang memakai VPN/rute yang memblokir port 22.

Verifikasi: Tes keterjangkauan port dengan Test-NetConnection 85.211.177.143 -Port 22 (PowerShell) atau nc -vz 85.211.177.143 22 (Linux); port harus terbaca TcpTestSucceeded : True atau succeeded.

Begitu sudah berhasil masuk ke prompt azureuser@..., kamu bisa langsung lanjut menjalankan pengecekan firewall (sudo ufw status numbered dan iptables) serta sysctl BBR dari langkah sebelumnya.

azureuser@network-relay:~$ sudo ufw status numbered

sudo iptables -S INPUT | grep -E '25565|LIMIT|limit|recent|REJECT|DROP'

Status: inactive

azureuser@network-relay:~$

Artinya firewall internal VM (ufw dan iptables) bersih dan bukan penyebab 60.0% loss di mtr --tcp -P 25565 tadi—tidak ada aturan LIMIT, recent, REJECT, maupun DROP (termasuk tidak ada kebijakan default DROP) di chain INPUT. Selama ufw nonaktif, penyaringan trafik masuk sepenuhnya ditangani oleh Azure NSG.

Dengan demikian, 60.0% loss tersebut hampir pasti murni perilaku mtr --tcp yang mengirim paket SYN tanpa menyelesaikan handshake (sehingga sebagian diabaikan lapisan jaringan Azure atau antrean SYN). Mumpung sudah berada di prompt azureuser@network-relay, langsung bereskan pemeriksaan frps dan aktifkan BBR di VM ini dalam satu jalan.

Cek service frps, versi, dan isi frps.toml (tanpa token)
Jalankan di terminal network-relay:

Bash
systemctl list-units --type=service '*frp*'
ps aux | grep '[f]rps'
Setelah lokasi binary dan file config terlihat dari output ps aux, tampilkan isinya tanpa membocorkan token:

Bash
grep -v -i 'token' /path/ke/frps.toml
(Ganti /path/ke/frps.toml sesuai path sebenarnya.)
Verifikasi: Nama unit systemd, nomor bindPort, dan opsi transport.* yang aktif tampil jelas tanpa baris auth.token.

Aktifkan TCP BBR, fq, dan tcp_fastopen=3 di network-relay
Muat modul tcp_bbr (aman dijalankan meski sudah bawaan kernel), simpan config persisten, lalu terapkan:

Bash
sudo modprobe tcp_bbr
sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_fastopen=3
EOF
sudo sysctl -p /etc/sysctl.d/99-mc-network.conf
Setelah itu, restart layanan frps (ganti <service_frps> dengan nama dari langkah 1) dan tunggu 3–5 detik agar frpc dari evknz tersambung ulang:

Bash
sudo systemctl restart <service_frps>
Verifikasi: Jalankan sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.ipv4.tcp_fastopen (harus keluar fq, bbr, dan 3), lalu cek soket aktif dengan ss -tin state established '( sport = :<bindPort> or dport = :<bindPort> )'—pastikan baris soket frp diawali bbr.

Pastikan tidak ada drop asli lewat tes TCP normal & cek sisi evknz
Di terminal evknz, jalankan tes handshake TCP normal 20 kali ke port 25565:

Bash
for i in {1..20}; do timeout 2 bash -c ': > /dev/tcp/85.211.177.143/25565' 2>/dev/null && printf "OK " || printf "FAIL "; sleep 1; done; echo
(Jika muncul beberapa FAIL padahal UFW/iptables kosong, baru kita periksa sudo nft list ruleset di Azure serta aturan NSG/DDoS.)
Verifikasi: Keluar 20 buah OK berturut-turut, memastikan jalur evknz → Azure:25565 bebas dari rate-limit atau packet loss tersembunyi.

Kirim ke sini output isi frps.toml (tanpa token), hasil ss -tin setelah restart, hasil OK/FAIL dari evknz, dan kalau sempat sekalian isi frpc.toml (tanpa token)—dari situ kita langsung susun perubahan exact untuk Tahap 4 (tcpMux/poolCount atau quic).

azureuser@network-relay:~$ systemctl list-units --type=service '*frp*'

ps aux | grep '[f]rps'

UNIT LOAD ACTIVE SUB DESCRIPTION

frps.service loaded active running frp server (Minecraft relay)



Legend: LOAD → Reflects whether the unit definition was properly loaded.

ACTIVE → The high-level unit activation state, i.e. generalization of SUB.

SUB → The low-level unit activation state, values depend on unit type.



1 loaded units listed. Pass --all to see loaded but inactive units, too.

To show all installed unit files use 'systemctl list-unit-files'.

root 2190 0.2 1.8 1347196 16736 ? Ssl Dec18 4:49 /opt/frp/frps -c /etc/frp/frps.toml

azureuser@network-relay:~$



azureuser@network-relay:~$ grep -v -i 'token' /path/ke/frps.toml

grep: /path/ke/frps.toml: No such file or directory

azureuser@network-relay:~$

Path /path/ke/frps.toml tadi hanya placeholder, itu sebabnya muncul No such file or directory. Dari output ps aux kamu, lokasi file aslinya adalah /etc/frp/frps.toml dengan nama service frps.service (binary /opt/frp/frps).

Langsung jalankan langkah berikut tanpa perlu mengganti nama apa pun di sisi Azure:

Baca isi /etc/frp/frps.toml (tanpa token), cek versi, dan port yang sedang didengarkan
Jalankan di terminal network-relay:

Bash
sudo grep -v -i 'token' /etc/frp/frps.toml
/opt/frp/frps -v
sudo ss -tulnp | grep frps
(Pakai sudo supaya tidak terganjal Permission denied kalau file config dikunci hanya untuk root.)
Verifikasi: Isi frps.toml tampil tanpa baris auth.token, versi frp tercetak, dan daftar port TCP/UDP yang aktif dipakai frps terlihat di output ss.

Aktifkan TCP BBR, fq, dan tcp_fastopen=3, lalu restart frps.service
Masih di network-relay (catatan: perintah restart akan memutus koneksi pemain beberapa detik sampai frpc menyambung ulang):

Bash
sudo modprobe tcp_bbr
sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_fastopen=3
EOF
sudo sysctl -p /etc/sysctl.d/99-mc-network.conf
sudo systemctl restart frps.service
Tunggu sekitar 5 detik agar frpc dari evknz tersambung kembali, lalu cek hasilnya:

Bash
sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.ipv4.tcp_fastopen
sudo ss -tinp state established | grep -A1 frps
Verifikasi: Output sysctl menampilkan fq, bbr, dan 3, lalu baris di bawah soket aktif frps pada ss -tinp diawali kata bbr (bukan cubic).

Cek apakah 60.0% loss di mtr --tcp tadi nyata dan lihat path frpc.toml di evknz
Pindah ke terminal evknz, lalu jalankan:

Bash
for i in {1..20}; do timeout 2 bash -c ': > /dev/tcp/85.211.177.143/25565' 2>/dev/null && printf "OK " || printf "FAIL "; sleep 1; done; echo
ps aux | grep '[f]rpc'
Setelah path file setelah opsi -c muncul di output ps aux, baca isinya tanpa token dengan perintah sudo grep -v -i 'token'  diikuti path file tersebut.
Verifikasi: Hasil tes koneksi menampilkan 20 kali OK berturut-turut (menandakan tidak ada rate-limit atau drop tersembunyi di port 25565), dan path beserta baris konfigurasi frpc.toml terbaca tanpa token.

Tempelkan ke sini hasil frps.toml (tanpa token), versi frps, output ss -tinp, hasil OK/FAIL, dan frpc.toml (tanpa token) dari evknz supaya kita bisa langsung susun penyetelan akhir tcpMux/poolCount atau uji quic yang pas dengan konfigurasi aktifmu.

azureuser@network-relay:~$ sudo grep -v -i 'token' /etc/frp/frps.toml

/opt/frp/frps -v

sudo ss -tulnp | grep frps

bindPort = 7000

allowPorts = [

{ single = 25565 },

{ single = 19132 }

]

0.72.1

udp UNCONN 0 0 *:19132 *:* users:(("frps",pid=2190,fd=8))

tcp LISTEN 0 4096 *:25565 *:* users:(("frps",pid=2190,fd=7))

tcp LISTEN 0 4096 *:7000 *:* users:(("frps",pid=2190,fd=3))

tcp LISTEN 0 4096 *:19132 *:* users:(("frps",pid=2190,fd=9))

azureuser@network-relay:~$

Config /etc/frp/frps.toml kamu masih standar polos (bindPort = 7000, tanpa opsi transport.* sama sekali), artinya frps 0.72.1 saat ini berjalan dengan multiplexing bawaan (tcpMux = true) di atas TCP port 7000. Catatan kecil: 19132/tcp juga ikut terbuka padahal Bedrock/Geyser normalnya cukup 19132/udp (kemungkinan ada entri proxy TCP sisa di frpc.toml—nanti bisa dirapikan sekalian bila tidak dipakai).

Jangan ubah /etc/frp/frps.toml dulu karena perubahan transport.tcpMux atau protokol (quic) wajib diterapkan bersamaan di sisi frps dan frpc agar tunnel tidak putus. Bereskan BBR di kedua mesin dan tarik frpc.toml dulu dalam dua langkah ini:

Aktifkan TCP BBR, fq, dan tcp_fastopen=3 di network-relay (Azure)
(Catatan: perintah restart akan memutus pemain selama beberapa detik sampai frpc tersambung ulang.)

Bash
sudo modprobe tcp_bbr
sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_fastopen=3
EOF
sudo sysctl -p /etc/sysctl.d/99-mc-network.conf
sudo systemctl restart frps.service
Tunggu sekitar 5 detik agar frpc dari evknz tersambung lagi, lalu cek soket di port 7000:

Bash
sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.ipv4.tcp_fastopen
sudo ss -tinp state established '( sport = :7000 or dport = :7000 )'
Verifikasi: sysctl menampilkan fq, bbr, dan 3, lalu baris detail soket frps pada ss -tinp diawali kata bbr (bukan cubic).

Aktifkan BBR di evknz, cek koneksi TCP 25565, dan baca frpc.toml
Pindah ke terminal evknz, aktifkan setelan kernel yang sama, lalu cari nama service dan path frpc.toml:

Bash
sudo modprobe tcp_bbr
sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_fastopen=3
EOF
sudo sysctl -p /etc/sysctl.d/99-mc-network.conf
systemctl list-units --type=service '*frp*'
ps aux | grep '[f]rpc'
Setelah nama service dan lokasi file -c muncul di output ps aux, restart service frpc tersebut (sudo systemctl restart <nama_service_frpc>), baca config tanpa token (sudo grep -v -i 'token' <path_frpc_toml>), cek soket port 7000, dan jalankan tes koneksi ke 25565:

Bash
sudo ss -tinp state established '( dport = :7000 or sport = :7000 )'
for i in {1..20}; do timeout 2 bash -c ': > /dev/tcp/85.211.177.143/25565' 2>/dev/null && printf "OK " || printf "FAIL "; sleep 1; done; echo
Verifikasi: Output ss -tinp di evknz juga diawali bbr, hasil tes 25565 menampilkan 20 kali OK berturut-turut, dan isi frpc.toml (tanpa baris token) terbaca jelas.

Tempelkan ke sini hasil ss -tinp (dari Azure dan evknz), OK/FAIL dari evknz, serta isi frpc.toml (tanpa token)—setelah itu kita langsung susun baris exact untuk Tahap 4 (frps.toml dan frpc.toml berpasangan) plus merapikan entri 19132/tcp bila memang tidak diperlukan.

azureuser@network-relay:~$ sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.ipv4.tcp_fastopen

sudo ss -tinp state established '( sport = :7000 or dport = :7000 )'

net.core.default_qdisc = fq

net.ipv4.tcp_congestion_control = bbr

net.ipv4.tcp_fastopen = 3

Recv-Q Send-Q Local Address:Port Peer Address:Port Process

0 0 [::ffff:172.16.0.4]:7000 [::ffff:182.9.2.213]:15777 users:(("frps",pid=14855,fd=6))

bbr wscale:10,7 rto:238 rtt:37.316/13.607 ato:40 mss:1440 pmtu:1500 rcvmss:1428 advmss:1448 cwnd:25 bytes_sent:3139 bytes_acked:3139 bytes_received:2569 segs_out:20 segs_in:23 data_segs_out:16 data_segs_in:15 bbr:(bw:2137520bps,mrtt:30.915,pacing_gain:2.88672,cwnd_gain:2.88672) send 7717869bps lastsnd:4389 lastrcv:4388 lastack:4315 pacing_rate 10208040bps delivery_rate 2138016bps delivered:17 app_limited busy:204ms rcv_rtt:33 rcv_space:14480 rcv_ssthresh:64088 minrtt:30.915 snd_wnd:71680

azureuser@network-relay:~$

Sisi Azure (network-relay) sudah beres penuh. Output sysctl dan ss -tinp mengonfirmasi konfigurasi aktif bekerja sesuai harapan:

BBR, fq, dan TCP Fast Open aktif: Ketiga parameter sudah terbaca fq, bbr, dan 3, serta soket aktif frps di port 7000 langsung memakai algoritma bbr (bukan cubic).

Latensi dasar bersih dan bebas antrean: minrtt: 30.915 ms (bahkan sedikit lebih rendah dari hasil mtr tadi), dengan Recv-Q: 0 dan Send-Q: 0. Angka rtt: 37.316/13.607 ms dan pacing_gain: 2.88672 itu wajar karena koneksi baru saja dibuka (segs_out: 20) dan BBR masih berada di fase awal (startup).

Rute langsung tanpa detour Tailscale & MTU sehat: Peer Address terbaca IP publik 182.9.2.213 (bukan IP Tailscale 100.x.x.x), dengan pmtu: 1500 dan mss: 1440—artinya tidak ada fragmentasi atau pembatasan MTU berat. (Catatan kecil: net.core.default_qdisc=fq diterapkan penuh di antarmuka jaringan saat boot; tidak perlu reboot sekarang karena BBR sudah melakukan pacing sendiri.)

Sisi Azure sudah bisa ditutup untuk sementara. Sekarang tinggal menyelesaikan sisi evknz dan Velocity/Paper agar kedua ujung tunnel sama-sama optimal:

Aktifkan BBR di evknz dan cek lokasi layanan frpc
Pindah ke terminal evknz, jalankan perintah ini sekaligus:

Bash
sudo modprobe tcp_bbr
sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_fastopen=3
EOF
sudo sysctl -p /etc/sysctl.d/99-mc-network.conf
systemctl list-units --type=service '*frp*'
ps aux | grep '[f]rpc'
Verifikasi: Output sysctl harus mencetak fq, bbr, dan 3, serta menampilkan nama service frpc dan path file config setelah opsi -c (misalnya frpc.service dan /etc/frp/frpc.toml).

Restart frpc, verifikasi bbr, dan baca isi frpc.toml (tanpa token)
Jalankan perintah berikut dengan mengganti nama service dan path config sesuai hasil langkah 1 (jangan salin kata dalam kurung sudut mentah-mentah):

Bash
sudo systemctl restart <nama_service_dari_langkah_1>
sleep 3
sudo ss -tinp state established '( dport = :7000 or sport = :7000 )'
sudo grep -v -i 'token' <path_config_dari_langkah_1>
Verifikasi: Baris soket frpc pada ss -tinp diawali kata bbr dan minrtt berada di kisaran ~30–35 ms, lalu seluruh isi frpc.toml tampil tanpa baris auth.token.

Pastikan port 25565 bebas drop tersembunyi (tutup temuan 60.0% mtr --tcp)
Masih di terminal evknz, jalankan 20 kali tes koneksi TCP normal ke port game publik:

Bash
for i in {1..20}; do timeout 2 bash -c ': > /dev/tcp/85.211.177.143/25565' 2>/dev/null && printf "OK " || printf "FAIL "; sleep 1; done; echo
Verifikasi: Muncul 20 kali OK berturut-turut, yang membuktikan angka 60.0% tadi murni perilaku probe mtr --tcp, bukan rate-limit atau packet loss sungguhan.

Terapkan optimasi di Pterodactyl (velocity.toml & server.properties)
Jika belum diubah pada langkah sebelumnya, buka File Manager kedua server di panel Pterodactyl:

Di velocity.toml (bagian [advanced]): set compression-level = 1 dan tcp-fast-open = true, lalu restart Velocity.

Di server.properties PaperMC (TRPL Survival): pastikan network-compression-threshold=-1 agar tidak terjadi kompresi dua kali.
Verifikasi: Velocity menyala tanpa error parsing di log console, dan pemain tetap bisa terhubung normal ke play.evdev.my.id.

Kirimkan hasil langkah 2 (ss -tinp + isi frpc.toml tanpa token) dan langkah 3 (OK/FAIL) dari evknz—dari situ kita langsung susun baris exact berpasangan untuk Tahap 4 (tcpMux/poolCount atau uji quic) sekaligus merapikan 19132/tcp bila memang tidak dipakai.

azureuser@network-relay:~$ sudo modprobe tcp_bbr

sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'

net.core.default_qdisc=fq

net.ipv4.tcp_congestion_control=bbr

net.ipv4.tcp_fastopen=3

EOF

sudo sysctl -p /etc/sysctl.d/99-mc-network.conf

systemctl list-units --type=service '*frp*'

ps aux | grep '[f]rpc'

net.core.default_qdisc = fq

net.ipv4.tcp_congestion_control = bbr

net.ipv4.tcp_fastopen = 3

UNIT LOAD ACTIVE SUB DESCRIPTION

frps.service loaded active running frp server (Minecraft relay)



Legend: LOAD → Reflects whether the unit definition was properly loaded.

ACTIVE → The high-level unit activation state, i.e. generalization of SUB.

SUB → The low-level unit activation state, values depend on unit type.



1 loaded units listed. Pass --all to see loaded but inactive units, too.

To show all installed unit files use 'systemctl list-unit-files'.

azureuser@network-relay:~$

Perintah tadi masih dijalankan di VM Azure (azureuser@network-relay), bukan di homelab evknz. Tidak ada yang rusak—isi /etc/sysctl.d/99-mc-network.conf di Azure sama persis dengan sebelumnya—itu saja alasan kenapa ps aux | grep '[f]rpc' kosong dan yang muncul masih frps.service.

Lanjutkan langkah berikut khusus di homelab evknz:

Pindah ke terminal evknz
Ganti ke tab/jendela terminal evknz, ketik exit jika sebelumnya SSH ke Azure langsung dari evknz, atau masuk dari perangkat lain di jaringan LAN yang sama dengan:

Bash
ssh evankece325@192.168.1.3
Verifikasi: Pastikan awal baris (prompt) terminal sudah bertuliskan evankece325@evknz:~$, bukan azureuser@network-relay:~$.

Aktifkan BBR di evknz dan cek lokasi service serta config frpc
Setelah berada di evankece325@evknz:~$, jalankan:

Bash
sudo modprobe tcp_bbr
sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_fastopen=3
EOF
sudo sysctl -p /etc/sysctl.d/99-mc-network.conf
systemctl list-units --type=service '*frp*'
ps aux | grep '[f]rpc'
Verifikasi: Output sysctl mencetak fq, bbr, dan 3, lalu muncul nama unit service frpc dan path file config setelah opsi -c pada baris ps aux.

Restart frpc, cek bbr di soket port 7000, dan baca frpc.toml
Ganti bagian NAMA_SERVICE dan PATH_CONFIG di bawah dengan nama asli dan lokasi file yang keluar dari langkah 2:

Bash
sudo systemctl restart NAMA_SERVICE
sleep 3
sudo ss -tinp state established '( dport = :7000 or sport = :7000 )'
sudo grep -v -i 'token' PATH_CONFIG
Verifikasi: Baris detail soket frpc pada ss -tinp diawali kata bbr dengan minrtt sekitar 30–35 ms, dan seluruh isi config frpc tampil tanpa baris token.

Pastikan port 25565 bebas drop tersembunyi
Masih di evankece325@evknz:~$, jalankan 20 kali uji koneksi TCP normal ke Azure:

Bash
for i in {1..20}; do timeout 2 bash -c ': > /dev/tcp/85.211.177.143/25565' 2>/dev/null && printf "OK " || printf "FAIL "; sleep 1; done; echo
Verifikasi: Muncul 20 kali OK berturut-turut, memastikan temuan 60.0% loss pada mtr --tcp tadi bukan drop atau rate-limit asli.

Setelah selesai, tempelkan hasil langkah 3 (ss -tinp + isi frpc.toml tanpa token) dan langkah 4 (OK/FAIL) dari evankece325@evknz supaya kita bisa langsung lanjut ke penyetelan frps.toml/frpc.toml (Tahap 4) dan perapian 19132/tcp.

evankece325@evknz:~$ sudo modprobe tcp_bbr

sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'

net.core.default_qdisc=fq

net.ipv4.tcp_congestion_control=bbr

net.ipv4.tcp_fastopen=3

EOF

sudo sysctl -p /etc/sysctl.d/99-mc-network.conf

systemctl list-units --type=service '*frp*'

ps aux | grep '[f]rpc'

net.core.default_qdisc = fq

net.ipv4.tcp_congestion_control = bbr

net.ipv4.tcp_fastopen = 3

UNIT LOAD ACTIVE SUB DESCRIPTION

frpc.service loaded active running frp client (Minecraft relay to Azure)



Legend: LOAD → Reflects whether the unit definition was properly loaded.

ACTIVE → The high-level unit activation state, i.e. generalization of SUB.

SUB → The low-level unit activation state, values depend on unit type.



1 loaded units listed. Pass --all to see loaded but inactive units, too.

To show all installed unit files use 'systemctl list-unit-files'.

root 579036 0.3 0.1 1277640 20308 ? Ssl Des18 6:38 /opt/frp/frpc -c /etc/frp/frpc.toml

evankece325@evknz:~$

Sisi kernel di evknz sudah aktif (fq, bbr, tcp_fastopen=3), dan nama layanan serta file konfigurasinya sudah terkonfirmasi: frpc.service dengan binary /opt/frp/frpc dan config /etc/frp/frpc.toml. Restart tetap diperlukan agar koneksi TCP yang baru dibuat oleh frpc juga ikut memakai bbr pada arah kirim dari evknz ke Azure (karena sysctl baru diterapkan setelah frps tadi di-restart).

Restart frpc.service, cek versi, verifikasi soket bbr, dan baca /etc/frp/frpc.toml
Jalankan langsung di evankece325@evknz:~$ (koneksi pemain akan putus beberapa detik saat frpc menyambung ulang):

Bash
sudo systemctl restart frpc.service
sleep 3
/opt/frp/frpc -v
sudo ss -tinp state established '( dport = :7000 or sport = :7000 )'
sudo grep -v -i 'token' /etc/frp/frpc.toml
Verifikasi: Baris soket aktif frpc pada ss -tinp diawali kata bbr (dengan minrtt sekitar 30–35 ms), versi frpc tercetak (0.72.1 bila sejajar dengan frps), dan isi frpc.toml tampil tanpa baris token.

Tutup pengecekan 60.0% loss pada mtr --tcp di port 25565
Masih di evankece325@evknz:~$, jalankan 20 kali uji koneksi TCP normal ke port game publik Azure:

Bash
for i in {1..20}; do timeout 2 bash -c ': > /dev/tcp/85.211.177.143/25565' 2>/dev/null && printf "OK " || printf "FAIL "; sleep 1; done; echo
Verifikasi: Keluar 20 kali OK berturut-turut, memastikan port 25565 bersih dari drop maupun rate-limit tersembunyi.

Pastikan tuning di panel Pterodactyl sudah terpasang (jika belum)
Buka File Manager Velocity dan Paper (TRPL Survival), pastikan velocity.toml bagian [advanced] memakai compression-level = 1 dan tcp-fast-open = true (lalu restart Velocity), serta server.properties Paper mempertahankan network-compression-threshold=-1.
Verifikasi: Log console Velocity tidak menampilkan error parsing dan pemain tetap bisa login normal ke play.evdev.my.id.

Kirimkan output dari langkah 1 (versi frpc, ss -tinp, dan isi /etc/frp/frpc.toml tanpa token) beserta langkah 2 (OK/FAIL) agar kita bisa langsung merapikan perubahan berpasangan Tahap 4 (tcpMux/poolCount atau uji quic) sekaligus mengecek entri 19132/tcp yang tadi ikut terbuka di Azure.

evankece325@evknz:~$ sudo systemctl restart frpc.service

sleep 3

/opt/frp/frpc -v

sudo ss -tinp state established '( dport = :7000 or sport = :7000 )'

sudo grep -v -i 'token' /etc/frp/frpc.toml

0.72.1

Recv-Q Send-Q Local Address:Port Peer Address:Port Process

0 0 192.168.1.3:38380 85.211.177.143:7000 users:(("frpc",pid=1728926,fd=6))

bbr wscale:7,10 rto:232 rtt:31.46/4.175 ato:40 mss:1428 pmtu:1500 rcvmss:1440 advmss:1448 cwnd:28 bytes_sent:2541 bytes_acked:2542 bytes_received:3139 segs_out:26 segs_in:22 data_segs_out:18 data_segs_in:16 bbr:(bw:3290896bps,mrtt:30.645,pacing_gain:2.88672,cwnd_gain:2.88672) send 10167578bps lastsnd:2346 lastrcv:2315 lastack:2315 pacing_rate 10268920bps delivery_rate 3291160bps delivered:19 app_limited busy:124ms rcv_space:14480 rcv_ssthresh:72744 minrtt:30.645 snd_wnd:62976 rcv_wnd:73728

serverAddr = "85.211.177.143"

serverPort = 7000



[[proxies]]

name = "mc-java"

type = "tcp"

localIP = "127.0.0.1"

localPort = 25565

remotePort = 25565



[[proxies]]

name = "mc-bedrock"

type = "udp"

localIP = "127.0.0.1"

localPort = 19132

remotePort = 19132



[[proxies]]

name = "mc-bedrock-tcp"

type = "tcp"

localIP = "127.0.0.1"

localPort = 19132

remotePort = 19132

evankece325@evknz:~$

Kedua ujung tunnel sekarang sudah sinkron dan bersih: frpc (evknz) dan frps (Azure) sama-sama versi 0.72.1, sama-sama memakai bbr pada port 7000, minrtt 30.645 ms (Recv-Q: 0, Send-Q: 0), serverAddr langsung ke IP publik 85.211.177.143, dan useCompression tidak aktif. Satu temuan kecil juga terjawab: port 19132/tcp yang tadi ikut terbuka di Azure berasal dari blok mc-bedrock-tcp di /etc/frp/frpc.toml.

Sekarang kita langsung eksekusi Tahap 4 — Opsi A (mematikan tcpMux dan menyiapkan connection pool agar trafik antar-pemain tidak saling menahan/head-of-line blocking saat chunk dikirim bersamaan). Ubah satu hal dulu dan jangan langsung menyentuh mc-bedrock-tcp supaya hasil uji A/B tetap murni.

Tahap 4 (Opsi A): Matikan tcpMux + Aktifkan Connection Pool
Selesaikan tes TCP 25565 & catat ping baseline setelah BBR aktif (evknz)
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 108 dari 151
FILE-INI          : part_108_dari_151.md
KATA-GLOBAL       : #450,510 s.d. #455,086 dari 650,101 kata
SHA256-ISI        : 3478ec583e00
ID-KELUAR         : [BATAS-108]  --> cocokkan dengan ID-MASUK di awal part_109_dari_151.md
BERLANJUT-KE      : part_109_dari_151.md (dimulai di kata global #455,087)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... Aktifkan Connection Pool Selesaikan tes TCP 25565 & catat ping baseline setelah BBR aktif (evknz)"
AWAL-BAGIAN-BARU  : "Tes 20 kali OK/FAIL tadi belum sempat ikut jalan; sekalian catat rata-rata ping in-game sekarang ..."
=============================================================== -->
